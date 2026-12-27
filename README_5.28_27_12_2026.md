# UC Health HL7 v2 to FHIR R4 Integration — Mirth Connect 4.5.2

A portfolio project demonstrating real-world HL7 v2 to FHIR R4 message translation using Mirth Connect. Built to handle the messy realities of healthcare integration: out-of-order messages, duplicate data, failed destinations, and local-to-standard code mapping.

## What This Project Does

**ADT Channel (port 6663)** — Patient registration and updates

This Mirth Connect channel receives HL7 v2 ADT messages — patient admissions (A01), outpatient registrations (A04), and demographic updates (A08). It converts each message into a FHIR R4 Bundle and protects against out-of-order messages by checking timestamps before overwriting patient data. The Bundle is sent to a FHIR server as a transaction.

**ORU Channel (port 6662)** — Lab results

This channel receives HL7 v2 ORU^R01 lab results containing OBR and OBX segments. It maps local lab codes to LOINC using a crosswalk lookup table, converts each result into a FHIR R4 Observation, and skips stale results by checking timestamps against a database log. The Bundle is sent to a FHIR server, and only results that succeed update the log.

## Architecture

```
  Hospital HIS / Lab System
         │
         │  HL7 v2 (MLLP/TCP)
         ▼
  ┌──────────────────────┐
  │   Mirth Connect      │
  │                      │
  │  ┌────────────────┐  │        ┌──────────────┐
  │  │ ADT Channel    │──┼──────▶ │              │
  │  │ (port 6663)    │  │  FHIR  │  HAPI FHIR   │
  │  └────────────────┘  │  R4    │  Server       │
  │                      │  JSON  │  (baseR4)     │
  │  ┌────────────────┐  │        │              │
  │  │ ORU Channel    │──┼──────▶ │              │
  │  │ (port 6662)    │  │        └──────────────┘
  │  └────────────────┘  │
  │         │            │
  │         ▼            │
  │  ┌────────────────┐  │
  │  │  PostgreSQL    │  │
  │  │  (timestamps   │  │
  │  │   & logs)      │  │
  │  └────────────────┘  │
  └──────────────────────┘
```

## Features

### ADT Channel
- **HL7 event mapping:** A01 (admit) → Patient + Encounter, A04 (outpatient) → Patient + Encounter, A08 (update) → Patient only
- **Idempotent writes:** conditional update (PUT with identifier) prevents duplicate FHIR resources
- **Stale message protection:** timestamps stored in PostgreSQL; old messages cannot overwrite newer patient data
- **Visit preservation:** stale messages skip the Patient update but still record new visits via conditional create
- **Multiple given names:** PID-5.2 split into separate FHIR array elements (handles "RAHUL ARJUN KUMAR")
- **Multiple addresses:** all PID-11 repetitions mapped with use code from PID-11.7 (home, work, billing)
- **Input validation:** rejects messages missing PID, PV1, MRN, patient name, or visit number
- **Gender and class mapping:** HL7 codes (M/F/O, I/O) mapped to FHIR value sets
- **DEBUG flag:** all debug logging behind a single switch; off in production to reduce DB writes

### ORU Channel
- **LOINC crosswalk:** local lab codes (NA, K, CL, CO2) mapped to LOINC codes via lookup table
- **Per-result stale check:** each OBX is checked individually, so one stale result does not block fresh ones in the same message
- **Comment attachment:** OBX string segments (ST) attached as notes to the matching test code Observation only
- **Comparator handling:** valueQuantity.comparator included only when the value has < or > prefix; omitted otherwise to pass strict FHIR validation (Epic, Cerner)
- **JSON logging:** result metadata logged as JSON objects instead of delimited strings to prevent delimiter collision
- **Queue on failure:** if the FHIR server is down, Mirth accepts the message (AA) and retries every 10 seconds
- **Smart error handling:** 4xx errors (bad data) stop retrying immediately; 5xx errors (server down) keep retrying
- **Database log:** results logged only after successful delivery; uses SQL conflict clause with `WHERE msg_time < EXCLUDED.msg_time` to prevent stale overwrites
- **DEBUG flag:** all debug logging behind a single switch; off in production to reduce DB writes

## HL7 to FHIR Mapping

### ADT — Patient Resource

| HL7 Field | FHIR Path | Notes |
|-----------|-----------|-------|
| PID-3.1 | Patient.identifier | system: urn:uchealth:mrn |
| PID-5.1 | Patient.name.family | |
| PID-5.2 | Patient.name.given | Split on space into separate array elements |
| PID-7 | Patient.birthDate | Formatted YYYY-MM-DD |
| PID-8 | Patient.gender | M→male, F→female, O→other |
| PID-11 (all reps) | Patient.address | All repetitions mapped; use from PID-11.7 (H→home, B→work, M→billing) |

### ADT — Encounter Resource

| HL7 Field | FHIR Path | Notes |
|-----------|-----------|-------|
| PV1-2 | Encounter.class | I→IMP, O→AMB |
| PV1-19 | Encounter.identifier | system: urn:uchealth:visit |
| — | Encounter.status | Always "in-progress" |

### ORU — Observation Resource

| HL7 Field | FHIR Path | Notes |
|-----------|-----------|-------|
| OBX-3 | Observation.code | Mapped via crosswalk to LOINC |
| OBX-5 | Observation.valueQuantity | value + unit from OBX-6 |
| OBX-14 | Observation.effectiveDateTime | Observation timestamp |
| OBX-11 | Observation.status | F→final, P→preliminary |
| OBX (ST type) | Observation.note | Comment text attached to numeric results |

## Failure Behavior

| Scenario | ACK Sent | Destination Status | Retry? |
|----------|----------|-------------------|--------|
| FHIR server returns 200 | AA | SENT | — |
| FHIR server returns 4xx (bad data) | AE | ERROR | No |
| FHIR server returns 5xx (server down) | AA | QUEUED | Yes, every 10s |
| FHIR server unreachable | AA | QUEUED | Yes, every 10s |
| Invalid HL7 message (missing fields) | AE | — | No |

## Database Setup

This project uses PostgreSQL for stale-message protection. Create the tables before deploying the channels:

```sql
-- ADT channel: tracks latest message time per patient
CREATE TABLE patient_log (
    mrn TEXT PRIMARY KEY,
    msg_time TEXT
);

-- ORU channel: tracks latest message time per lab result
CREATE TABLE message_log (
    result_id TEXT PRIMARY KEY,
    msg_time TEXT,
    status TEXT,
    value TEXT
);

-- ORU channel: maps local lab codes to LOINC
CREATE TABLE code_crosswalk (
    local_code TEXT PRIMARY KEY,
    loinc_code TEXT,
    display TEXT
);

-- Seed the crosswalk table
INSERT INTO code_crosswalk VALUES ('NA', '2951-2', 'Sodium');
INSERT INTO code_crosswalk VALUES ('K', '2823-3', 'Potassium');
INSERT INTO code_crosswalk VALUES ('CL', '2075-0', 'Chloride');
INSERT INTO code_crosswalk VALUES ('CO2', '1963-8', 'Carbon Dioxide');
```

## Setup Instructions

1. Install Mirth Connect 4.5.2
2. Install PostgreSQL and create the tables above
3. In Mirth, go to Settings → Configuration Map and add these keys:
   - `db_password` — your PostgreSQL password
   - `db_url` — `jdbc:postgresql://localhost:5432/postgres`
   - `db_driver` — `org.postgresql.Driver`
4. Import the two channel XML files from the `exports/` folder
5. Deploy both channels
6. Send test messages using the samples below (via TCP/MLLP on the channel's port)

## Test Messages

### ADT — Admit (A01)
```
MSH|^~\&|MERIDIAN|MRL|UCHEALTH|UCHCLINIC|202701171400||ADT^A01|MRL001001|T|2.3
EVN|A01|202701171400
PID|1||MRN9001^^^UCHEALTH^MR||SHARMA^RAHUL||19900415|M|||45 RESIDENCY ROAD^^BENGALURU^KA^560025
PV1|1|I|WARD1^101^A||||1234^NAIR^ASHA|||MED|||||||||V9001
```

### ADT — Outpatient Registration (A04)
```
MSH|^~\&|MERIDIAN|MRL|UCHEALTH|UCHCLINIC|202701171430||ADT^A04|MRL001002|T|2.3
EVN|A04|202701171430
PID|1||MRN9001^^^UCHEALTH^MR||SHARMA^RAHUL||19900415|M|||45 RESIDENCY ROAD^^BENGALURU^KA^560025
PV1|1|O|OPD^12^A||||1234^NAIR^ASHA|||MED|||||||||V9002
```

### ADT — Update (A08)
```
MSH|^~\&|MERIDIAN|MRL|UCHEALTH|UCHCLINIC|202701171500||ADT^A08|MRL001003|T|2.3
EVN|A08|202701171500
PID|1||MRN9001^^^UCHEALTH^MR||SHARMA^RAHUL||19900415|M|||50 NEW ADDRESS^^BENGALURU^KA^560001
PV1|1|O|OPD^12^A||||1234^NAIR^ASHA|||MED|||||||||V9002
```

### ORU — Lab Result
```
MSH|^~\&|MERIDIAN|MRL|UCHEALTH|UCHCLINIC|202701011030||ORU^R01|MRL900001|T|2.3
PID|1||MRN9001^^^UCHEALTH^MR||SHARMA^RAHUL
OBR|1||ORD5001|BMP|||202701011030
OBX|1|NM|NA||140|mEq/L|136-145|N|||F|||202701011030
OBX|2|ST|NA||Sample not hemolysed||||F|||202701011030
OBX|3|NM|K||4.1|mEq/L|3.5-5.1|N|||F|||202701011030
```

## Known Limitations

- **No A03 (discharge) or A40 (merge):** visits are never closed; duplicate patients are not merged (planned — see Issues)
- **No queue alerting:** when messages pile up in the retry queue, nobody is notified
- **ORU all-stale message:** if every result in a message is stale, the channel returns AR with generic text instead of a clear reason
- **Four lab codes only:** crosswalk table covers NA, K, CL, CO2; a production system would have thousands

## Tools Used

- **Mirth Connect 4.5.2** — integration engine
- **HAPI FHIR R4 public server** — test FHIR destination
- **PostgreSQL** — stale-message timestamp storage
- **HL7 v2.3** — source message format
- **FHIR R4** — target standard

## Author

**Shubham Patil** — HL7 Analyst

---
*Built as a portfolio project to demonstrate HL7-to-FHIR translation, error handling, and message deduplication in Mirth Connect.*
