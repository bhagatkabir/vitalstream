# Healthcare IoT Monitoring Platform — Design

A platform on AWS that collects readings from medical devices, links each reading to a patient, stores it, and alerts staff when something is wrong. Many hospital groups (tenants) share it, and each one's data is kept separate. **All data is fake (synthetic).**

## 1. Overview

```mermaid
flowchart LR
    SIM[Device simulator] --> ING[Ingestion API]
    ING --> RAW[[readings.raw]]
    RAW --> SP[Stream processor]
    SP --> CLEAN[[readings.clean]]
    CLEAN --> AE[Alert engine]
    AE --> ALERTS[[alerts]]
    ALERTS --> NOTIF[Notification service]

    GEN[Data generator] --> META[(Platform metadata)]
    GEN --> VAULT[(Identity vault)]
    ING --> META
    SP --> META
    SP --> TSDB[(TimescaleDB + Redis)]
    RAW --> S3RAW[(S3 raw archive)]
    CLEAN --> S3PQ[(S3 Parquet)] --> ATH[Athena]

    TSDB --> READ[Read API]
    READ <--> APP[Clinician app]
    READ <--> AIS[AI summary service] <--> LLM[LLM]
    NOTIF --> IDS[Identity service]
    READ --> IDS
    IDS --> VAULT
```

## 2. Scale

- 100,000 devices, one reading every 5 seconds (interval is configurable)
- About 20,000 readings per second
- About 1.7 billion readings per day

## 3. Technology

| Part | Choice |
|---|---|
| Services | Python, FastAPI, Pydantic on AWS ECS Fargate |
| Device connection | HTTPS through a load balancer (ALB) |
| Messaging | Kafka (Amazon MSK) |
| Reading history | TimescaleDB |
| Latest value per device | Redis |
| Archive and reports | S3 + Athena (via Firehose) |
| Staff login | Cognito |
| Alerts | Fixed message templates via SNS / email / push |
| Summaries | LLM, without patient names |
| Monitoring | OpenTelemetry → CloudWatch |
| Infrastructure | Terraform, GitHub Actions |

## 4. How a reading flows

1. The **device** sends a reading with a unique `event_id` and its API key. If it gets no reply, it sends the same reading again with the same `event_id`.
2. The **Ingestion API** checks the API key, finds the device's tenant, validates the reading, and puts it on Kafka (`readings.raw`). It replies `202` once Kafka has it.
3. **Firehose** copies every raw reading to S3.
4. The **Stream processor** cleans the reading, finds which patient wears the device, saves it to TimescaleDB (skipping duplicates), updates Redis, and puts it on `readings.clean`. Bad readings go to `readings.dlq`.
5. The **Alert engine** checks the rules and puts alerts on the `alerts` topic.
6. The **Notification service** sends the alert to staff.
7. The **Read API** serves data to the clinician app, only for the user's own tenant.

## 5. Patients

- Patients are created only by the **data generator**, before the platform runs. No API adds them.
- Each patient gets a random ID called `patient_ref`. It is the only patient ID used across the platform.
- The `patient_ref` is random (not built from the name or MRN), never changes, and is never reused.

### Where patient data lives

| Store | What it holds | Who can read it |
|---|---|---|
| **Identity vault** | `patient_ref` + name, MRN, date of birth, ward, bed | Identity service only |
| **Platform metadata** | `patient_ref` + age band, sex, alert profile, status | All platform services |
| **device_assignments** (platform metadata) | which device is on which `patient_ref`, from when to when | Stream processor |
| **Readings** (TimescaleDB, Kafka, S3) | `patient_ref` stamped on each reading | Platform services |

The two halves are joined only by the `patient_ref`.

### Example: Emma Clarke

The data generator creates Emma and gives her `patient_ref = 7f3c9a2e…`.

**Identity vault** (who she is):
```
patient_ref: 7f3c9a2e…   name: Emma Clarke   MRN: MRN-004512
date_of_birth: 1961-04-12   ward: Ward 3   bed: 12
```

**Platform metadata** (no identity):
```
patient_ref: 7f3c9a2e…   age_band: 60-69   sex: F
alert_profile: adult_standard   status: admitted
```

**device_assignments:**
```
device_id: D-1042   patient_ref: 7f3c9a2e…   from: 2026-12-15 08:40   to: (still active)
```

### How a reading gets the patient_ref

1. Device `D-1042` sends a reading: `SpO₂ 88%`. It doesn't know about any patient.
2. The **Stream processor** looks up `device_assignments`: *who wore D-1042 at this time?* → `7f3c9a2e…`
3. It stamps the reading with `patient_ref: 7f3c9a2e…` and saves it.
4. The **Alert engine** uses the platform metadata (`adult_standard`, `admitted`) to decide that 88% is too low, and raises an alert with `patient_ref` only.
5. The **Notification service** asks the **Identity service** for the ward and bed → `Ward 3, Bed 12`, and sends: *"CRITICAL · Ward 3 Bed 12: SpO₂ 88%"*.
6. In the **clinician app**, a logged-in nurse sees the name "Emma Clarke", resolved through the Read API and the Identity service.

Her name never travels with the reading. Only the `patient_ref` does.

## 6. Alert notifications

1. The alert contains only the `patient_ref`.
2. The Notification service picks a fixed template, for example: `CRITICAL · Ward 3 Bed 12: SpO₂ 88% (below 90) for 2 min`.
3. It asks the Identity service for the **ward and bed only**, never the name.
4. It sends the message to the on-duty staff and starts an escalation timer.
5. It does not keep the ward and bed anywhere after sending.
6. If the Identity service is slow, the alert is still sent with the device location.

## 7. Main rules

- Every reading is linked to the patient wearing the device at that time.
- Retried readings are stored only once (thanks to `event_id`).
- Names and beds stay in the identity vault. Everything else uses `patient_ref`.
- The tenant always comes from the login or API key, never from the request body.

## 8. Data

**Platform metadata**

| Table | Main columns |
|---|---|
| tenants | tenant_id, name |
| facilities | facility_id, tenant_id |
| patients | patient_ref, tenant_id, facility_id, age_band, sex, alert_profile, status |
| devices | device_id, tenant_id, facility_id, api_key_hash |
| device_assignments | device_id, patient_ref, assigned_from, assigned_to |
| readings | event_id, tenant_id, device_id, patient_ref, ts, values |

**Identity vault**

| Table | Main columns |
|---|---|
| identities | patient_ref, tenant_id, mrn, first_name, last_name, date_of_birth, sex, admitted_at, discharged_at |
| bed_assignments | patient_ref, facility_id, ward, bed, from, to |
| access_log | caller, patient_ref, fields, purpose, time |

Never stored: phone numbers, addresses, national IDs.

**Finding the patient for a reading**

```sql
SELECT patient_ref FROM device_assignments
WHERE device_id = :device_id
  AND assigned_from <= :reading_ts
  AND (assigned_to IS NULL OR assigned_to > :reading_ts);
```

A device has only one active patient at a time. Readings from a device with no patient are kept but raise no alerts.

## 9. Kafka topics

| Topic | Contains | Written by | Read by |
|---|---|---|---|
| readings.raw | Readings as received | Ingestion API | Stream processor, Firehose |
| readings.clean | Cleaned readings with patient_ref | Stream processor | Alert engine, Firehose |
| readings.dlq | Failed readings and the reason | Stream processor | Operators |
| alerts | Alerts (patient_ref only) | Alert engine | Notification service, Read API |

Messages are keyed by tenant + device, so each device's readings stay in order.

## 10. Where data is read from

| Question | Source |
|---|---|
| A patient's last 6 hours | TimescaleDB |
| Current reading of every device | Redis |
| Long-term reports | Athena on S3 |
| Replay old data | S3 raw archive |
| Who is this patient, which bed | Identity service |

## 11. Alerts and AI summaries

**The alert engine handles:**
- Limits (for example, SpO₂ below 90%)
- Conditions that last (for example, heart rate above 120 for 5 minutes)
- Devices that stop sending
- Not repeating the same alert again and again
- Escalation if nobody acknowledges

**AI summaries** (shift handovers, trends, daily reports):
1. The LLM gets placeholders like `{{PATIENT_NAME}}` instead of real names, plus the readings.
2. The output is checked. If it fails, a plain non-AI summary is used.
3. Summaries are stored with the placeholders. Names are filled in only when a logged-in user opens them.

Alerts never use AI.

## 12. Fake data tools

- **Data generator:** creates tenants, facilities, patients, devices and assignments. Uses a fixed seed so the same data can be made again.
- **Device simulator:** sends realistic readings and can add problems on purpose (spikes, silent devices, retries, bad data) to test that alerts fire.

## 13. Reliability and security

- Kafka keeps 3 copies of every message, and nothing is lost once accepted.
- Failed readings retry, then go to the DLQ. Data can be replayed from S3.
- Everything runs across multiple AWS availability zones.
- Each tenant sees only its own data.
- API keys are stored as hashes. Secrets are in AWS Secrets Manager.
- All data is encrypted, in transit and at rest.
- Alarms on lag, failures, alert delay and database speed.
