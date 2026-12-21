# Development Plan

How we will build the platform: the workflow, the phases, and the GitHub milestones and issues.

Related: [design.md](../design.md) · [requirement.md](../requirement.md)

---

## 1. How we work

### Tools

- **Spec Kit** for spec-driven development (one spec per feature).
- **GitHub** milestones (one per phase) and issues (one per feature).
- **Local first:** everything runs on Docker Compose. AWS (ECR, Fargate, MSK) comes later.

### Flow for every issue

1. Pick an issue from the current milestone.
2. Create a branch: `NNN-short-name` (for example, `001-tenant-database`).
3. Run Spec Kit:

   | Step | Command | Output |
   |---|---|---|
   | Write the spec | `/speckit.specify` | `specs/NNN-name/spec.md` |
   | Clear up open points | `/speckit.clarify` | Updated spec |
   | Plan the build | `/speckit.plan` | `plan.md`, data model, contracts |
   | Break into tasks | `/speckit.tasks` | `tasks.md` |
   | Check consistency | `/speckit.analyze` | Report |
   | Build it | `/speckit.implement` | Code and tests |

4. Open a pull request that links the issue (`Closes #N`).
5. Review, merge to `main`, and the issue closes.

### One-time setup

- Install Spec Kit in the repo.
- Run `/speckit.constitution` once to record the project rules (see below).

### Project rules (constitution)

- All data is synthetic. No real patients.
- No names, MRN or beds outside the identity vault.
- The tenant always comes from credentials, never from the request body.
- Every reading has a device-made `event_id`, and is stored only once.
- Every feature has tests and runs locally with Docker Compose.
- Python, FastAPI, Pydantic for all services.

---

## 2. Changes made to the original phases

The original phases were kept in the same order. These changes were applied to the milestones in section 3:

| # | Item | Problem | Change applied |
|---|---|---|---|
| 1 | Reading every **4 s** | Design says 5 s. At 4 s, 100k devices = 25,000 readings/s, not 20,000. | The interval is a simulator setting (default 5 s). Load tests cover both 20k/s and 25k/s. |
| 2 | **Patient data in Phase 3** | The stream processor (Phase 2) needs `patient_ref` to link readings, and alerts need patient status and alert profile. | Seed patients and device assignments in **Phase 1** with the rest of the synthetic data. Keep the Identity service for Phase 3. |
| 3 | "Patient service to add **real** patient data" | The design is 100% synthetic, with no patient API. | Rename to **Identity service** (reads the vault, logs every access). |
| 4 | Kafka "**raw archiver**" acknowledges the API | Kafka itself confirms the write; the API then replies `202`. There is no archiver in between. | Ingestion API publishes to `readings.raw` and replies `202` after Kafka confirms. The S3 archiver (Firehose) comes in Phase 2. |
| 5 | Kafka "ack and **delete**" | Kafka doesn't delete messages when they are read; it removes them after a retention period. | Phase 1: a simple consumer that logs events, with short topic retention. |
| 6 | Listener and simulator "in **one ECR**" | ECR stores images; each service should have its own image. | One image per service. Run both locally with Docker Compose. Push to ECR in Phase 2. |
| 7 | **Glue jobs and Redshift** | The design uses Firehose → S3 Parquet → Athena. Redshift isn't in the design and adds cost. | Drop Redshift. Use a Glue Data Catalog table (or crawler) so Athena can query the Parquet data. |
| 8 | **Alert engine** not listed | Phase 2 says "prepare alert messages", but the rules engine itself is a big piece. | Add an explicit alert engine issue: limits, sustained conditions, silent devices, de-duplication. |
| 9 | **Missing pieces** | Not in any phase: Redis latest values, DLQ, Read API + Cognito, clinician app, escalation and acknowledgement, Terraform/CI, monitoring. | Added to the phases below. |
| 10 | **Testing only in Phase 4** | Bugs found late are costly, and alerts are safety-critical. | Every issue ships with tests. Phase 4 is for load, end-to-end, security and compliance testing. |

---

## 3. Milestones and issues

### Milestone 1 — Foundation and ingestion

**Goal:** synthetic data exists, devices send readings, the API authenticates them and puts them on Kafka.

| # | Issue | Done when |
|---|---|---|
| 1.1 | Repo setup: Spec Kit, constitution, folder layout, Docker Compose, CI (lint + tests) | `docker compose up` works and CI runs on every PR |
| 1.2 | Platform metadata database: tenants, facilities, devices, patients, device_assignments | Migrations run; row-level security by tenant |
| 1.3 | Identity vault database: identities, bed_assignments, access_log | Separate schema and separate credentials |
| 1.4 | Data generator: tenants, facilities, devices, API keys, patients, assignments | Same seed → same data; consistency check passes |
| 1.5 | Device simulator: readings every N seconds (setting), retries with the same `event_id` | Readings visible in the API logs |
| 1.6 | Ingestion API: API key auth (cached), tenant and facility lookup, Pydantic validation | Bad key → 401; bad data → 422 |
| 1.7 | Kafka locally: `readings.raw` topic, keyed by tenant + device, `acks=all` | API replies `202` only after Kafka confirms |
| 1.8 | Raw event consumer (temporary): logs events from `readings.raw` | Events from the simulator show up end to end |

**Output:** tenant and patient data, a running simulator, an authenticated ingestion API, and events flowing through Kafka.

### Milestone 2 — Processing, storage and alerts

**Goal:** readings are cleaned, stored, archived and checked for alerts.

| # | Issue | Done when |
|---|---|---|
| 2.1 | Kafka topics: `readings.clean`, `readings.dlq`, `alerts`; consumer groups | Topics created by script |
| 2.2 | Stream processor: normalise, find `patient_ref`, save to TimescaleDB (skip duplicates) | Retried readings stored once |
| 2.3 | Redis latest value per device | Newer readings only overwrite older ones |
| 2.4 | DLQ handling: retry with backoff, failed readings go to `readings.dlq` with the reason | Malformed simulator readings land in the DLQ |
| 2.5 | Raw archive: Firehose `readings.raw` → S3 (by date and tenant) | Raw files appear in S3 |
| 2.6 | Analytics copy: Firehose `readings.clean` → S3 Parquet + Glue catalog table | Parquet files queryable |
| 2.7 | Alert engine: limits, sustained conditions, silent devices, de-duplication | Simulator-injected problems raise alerts |
| 2.8 | Alert events to the `alerts` topic (`patient_ref` only) | No names or beds in alert events |
| 2.9 | AWS setup with Terraform: ECR (one image per service), ECS Fargate, MSK | Services run in AWS dev environment |

**Output:** clean readings in TimescaleDB and Redis, raw and Parquet copies in S3, and alerts on Kafka.

### Milestone 3 — Notifications, identity, read API and AI

**Goal:** staff receive alerts, view data in the app, and get AI summaries.

| # | Issue | Done when |
|---|---|---|
| 3.1 | Identity service: `resolve(patient_ref, purpose, fields, at)`, access checks, access log | Every lookup logged; alert purpose gets ward and bed only |
| 3.2 | Notification service: fixed templates, ward and bed lookup, SNS / email / push | Alerts reach staff with no names |
| 3.3 | Notification fallback: send with device location if Identity is slow | Alert still sent when Identity is down |
| 3.4 | Staff, duty roster, escalation and acknowledgement | Unacknowledged alerts escalate |
| 3.5 | Read API with Cognito: history, latest values, alerts, tenant-scoped | Tenant A cannot see tenant B |
| 3.6 | Clinician app: login, patients, live vitals, alerts, acknowledge | Names shown only after login |
| 3.7 | AI summary service: placeholders, output checks, non-AI fallback | No names sent to or stored from the LLM |
| 3.8 | Athena reports: per-facility trends and daily reports | Report queries run on Parquet data |

**Output:** end-to-end alerting to staff, a working clinician app, AI summaries and Athena reports.

### Milestone 4 — Testing, compliance and scale

**Goal:** prove the platform is correct, safe and fast enough.

| # | Issue | Done when |
|---|---|---|
| 4.1 | End-to-end tests: simulator ground truth vs alerts raised | Every injected problem raises the right alert |
| 4.2 | Regression suite in CI | Runs on every PR to `main` |
| 4.3 | Privacy check: scan Kafka, logs, traces, LLM prompts and summaries for names | Zero hits |
| 4.4 | Tenant isolation tests across all APIs | No cross-tenant access |
| 4.5 | Security review: encryption, secrets, API key rotation, IAM | Checklist complete |
| 4.6 | Monitoring and alarms: consumer lag, DLQ size, alert latency, DB write latency | Dashboards and alarms live |
| 4.7 | Load test at target scale (20–25k readings/s) | No data loss; lag stays bounded |
| 4.8 | Reliability tests: kill a broker / service, replay from S3 and DLQ | Recovers with no data loss |

**Output:** a tested, monitored platform that meets the design targets.

---

## 4. Open questions

- Which vital signs does a reading contain, and in what units?
- Which LLM do we use?
- Which notification channels for the demo: email only, or SMS and push too?
- Is a clinician app UI in scope, or only the Read API?
