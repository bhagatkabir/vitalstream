<!--
Sync Impact Report
- Version change: (template, unversioned) → 1.0.0
- Modified principles: all template placeholders replaced (initial ratification)
- Added principles:
  I. Patient Privacy by Design (NON-NEGOTIABLE)
  II. Tenant Isolation (NON-NEGOTIABLE)
  III. Synthetic Data Only
  IV. No Data Loss, Exactly-Once Storage
  V. Deterministic, Safety-First Alerting
  VI. Safe AI Use
  VII. Test-Required
  VIII. Local First, Simple First
- Added sections: Technology and Security Constraints; Development Workflow; Governance
- Removed sections: none
- Templates: plan-template.md "Constitution Check" reads this file at runtime; no template edits
- Deferred TODOs: none
-->

# VitalStream Constitution

Healthcare IoT Monitoring Platform. Sources: `docs/design.md`, `docs/requirement.md`,
`docs/development/development-plan.md`.

## Core Principles

### I. Patient Privacy by Design (NON-NEGOTIABLE)

- `patient_ref` (random, immutable, never reused) MUST be the only patient identifier used
  outside the identity vault.
- Name, MRN, date of birth, ward and bed MUST live only in the identity vault. Only the
  Identity service MAY read the vault, and every lookup MUST be logged (caller, patient_ref,
  fields, purpose, time).
- Names, MRN, date of birth, ward and bed MUST NOT appear in Kafka messages, logs, metrics,
  traces, error messages, alert events or LLM prompts.
- Phone numbers, addresses and national IDs MUST NOT be stored anywhere.
- Callers MUST receive only the fields their purpose allows (alerts get ward and bed, never
  the name).
- Ward and bed fetched for a notification MUST NOT be stored or logged after sending.

**Rationale:** separating identity from clinical data limits the impact of any leak to a
random reference that means nothing without the vault.

### II. Tenant Isolation (NON-NEGOTIABLE)

- `tenant_id` MUST come only from the authenticated login (Cognito) or the device API key,
  never from a request body, query parameter or client-controlled header.
- Every table holding tenant data MUST have a `tenant_id` column protected by row-level
  security.
- Every query, cache key (`{tenant_id}:...`) and Kafka message key (tenant + device) MUST be
  tenant-scoped.
- Every feature that reads data MUST include a test proving tenant A cannot see tenant B.

**Rationale:** hospital groups share the platform; a cross-tenant leak is a breach.

### III. Synthetic Data Only

- All data MUST be created by the data generator with a fixed seed and marked synthetic.
- Real patient data MUST NOT be used in any environment. No API MAY create patients.

**Rationale:** the platform is built and tested without real health data; the same seed must
always reproduce the same data.

### IV. No Data Loss, Exactly-Once Storage

- Every reading MUST carry a device-generated `event_id`; retries MUST reuse it, and storage
  MUST be unique on (`event_id`, `ts`).
- The Ingestion API MUST reply `202` only after Kafka confirms the write (`acks=all`,
  replication factor 3).
- Consumers MUST commit offsets only after their work is durably saved. All handlers MUST be
  idempotent.
- Failures MUST retry with backoff, then go to `readings.dlq` with the reason. Nothing MAY be
  dropped silently.
- Data MUST be replayable from the S3 raw archive.

**Rationale:** missing or duplicated vital signs can hide or invent a clinical problem.

### V. Deterministic, Safety-First Alerting

- Alerts MUST be raised only by rule-based logic. AI/LLMs MUST NOT raise, suppress or route
  alerts.
- Alert events MUST contain `patient_ref` only. Messages MUST use fixed templates.
- An alert MUST still be sent when a dependency (e.g. the Identity service) is slow or down,
  using the device location as fallback.
- Every alert rule MUST have tests, including simulator-injected problems.

**Rationale:** alerts are safety-critical and must be predictable, explainable and always
delivered.

### VI. Safe AI Use

- The LLM MUST receive placeholders (e.g. `{{PATIENT_NAME}}`), never real identities.
- LLM output MUST be validated; on failure a plain non-AI summary MUST be used.
- Summaries MUST be stored with placeholders. Names are filled in only for a logged-in user
  at view time.

**Rationale:** AI is a convenience for summaries, never a channel for identity data or a
single point of failure.

### VII. Test-Required

- Every feature MUST ship with unit and integration tests, and CI MUST pass before merge.
- Privacy, tenant-isolation and idempotency rules MUST have explicit tests.
- Contracts (Kafka message schemas, API schemas) MUST be versioned Pydantic models covered by
  contract tests.

**Rationale:** bugs found late are costly, and in this domain they can affect patient safety.

### VIII. Local First, Simple First

- Every service MUST run locally with Docker Compose before it is deployed to AWS.
- The stack in `docs/design.md` is the default. Any new technology or service MUST be
  justified in the feature's `plan.md`.
- One service = one container image = one ECR repository.

**Rationale:** fast local feedback and a small, known stack keep the system understandable.

## Technology and Security Constraints

- **Stack:** Python 3.12+, FastAPI, Pydantic v2 for all services; Kafka (Amazon MSK),
  TimescaleDB, Redis, S3 + Firehose + Athena, Cognito, ECS Fargate.
- **Infrastructure:** all AWS resources MUST be defined in Terraform. Manual console changes
  are not allowed. CI/CD runs on GitHub Actions.
- **Encryption:** all data MUST be encrypted in transit (TLS) and at rest (KMS).
- **Secrets:** API keys MUST be stored only as hashes. Secrets MUST live in AWS Secrets
  Manager (or an uncommitted `.env` locally); secrets MUST NOT be committed.
- **Access:** each service MUST have its own least-privilege IAM role.
- **Availability:** production runs across multiple availability zones.
- **Observability:** structured JSON logs and OpenTelemetry metrics/traces to CloudWatch.
  All telemetry MUST comply with Principle I.
- **Scale:** the target is 100,000 devices at 20,000 readings/s. Changes on the reading path
  MUST NOT reduce throughput below target.

## Development Workflow

- One GitHub issue = one Spec Kit feature = one branch (`NNN-short-name`) = one PR
  (`Closes #N`).
- Flow: `/speckit.specify` → `/speckit.clarify` → `/speckit.plan` → `/speckit.tasks` →
  `/speckit.analyze` → `/speckit.implement`.
- Every `plan.md` MUST include a Constitution Check. Any deviation MUST be documented with a
  reason and approved in review.
- PR review MUST verify privacy, tenant isolation and idempotency.

## Governance

- This constitution overrides all other practices and documents.
- Amendments require a PR stating the reason and reviewing the impact on existing specs and
  plans.
- Versioning follows semantic versioning: MAJOR = a principle removed or redefined;
  MINOR = a principle or section added or materially expanded; PATCH = wording and
  clarifications.
- Compliance is checked in every plan's Constitution Check and in every PR review.

**Version**: 1.0.0 | **Ratified**: 2026-12-21 | **Last Amended**: 2026-12-21
