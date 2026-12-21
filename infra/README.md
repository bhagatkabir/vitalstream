# infra

Infrastructure as code. All AWS resources are defined in Terraform; no manual console changes
(see the constitution).

Planned contents:

| Folder | Contents |
|---|---|
| `terraform/` | Terraform for the AWS dev environment (VPC, MSK, ECR, ECS Fargate, S3, Firehose, ...) |
| `local/` | Local helpers for Docker Compose (e.g. Kafka topic scripts) |
