# services

One folder per platform service. Each service is a Python (FastAPI, Pydantic) app with its own
Dockerfile, tests and container image (one ECR repo per service).

Planned services:

| Folder | Service | Milestone |
|---|---|---|
| `ingestion-api/` | Ingestion API: API key auth, validation, publish to `readings.raw` | M1 |
| `stream-processor/` | Normalise, link `patient_ref`, save to TimescaleDB and Redis, DLQ | M2 |
| `alert-engine/` | Rule-based alerts to the `alerts` topic | M2 |
| `identity/` | Identity service: the only reader of the identity vault | M3 |
| `notification/` | Alert notifications with fixed templates | M3 |
| `read-api/` | Read API with Cognito, tenant-scoped | M3 |
| `ai-summary/` | AI summaries with placeholders and non-AI fallback | M3 |
