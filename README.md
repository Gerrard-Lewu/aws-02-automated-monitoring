# AWS Monitoring and Operational Automation

Project 2 of a three-part AWS cloud-engineering portfolio. This project will
add meaningful monitoring, dashboards, alarms, and notifications to the
private EC2 workload established in Project 1. It treats that infrastructure
as a stable dependency rather than rebuilding it.

**Status:** planning and repository foundation. No Project 2 AWS resources
have been created yet.

[Product requirements](docs/PRD.md) · [Project 1 handoff](docs/project-1-handoff.md) · [Architecture overview](docs/architecture/overview.md) · [Scope boundaries](docs/scope-boundaries.md) · [Source notes](docs/source-notes.md)

## Why this project

A small team should not need an engineer to manually inspect a server all day
to learn that it is unhealthy. Project 2 will collect useful operating data,
make it visible, and notify an operator when a defined threshold is crossed.

The work demonstrates AWS observability fundamentals while keeping a clear
boundary: Project 1 owns secure infrastructure; Project 2 owns observing it;
Project 3 will own automated Terraform delivery.

## Intended architecture

```mermaid
flowchart LR
    EC2["Private Amazon Linux EC2\nfrom Project 1"]
    SSM["AWS Systems Manager"]
    Agent["CloudWatch Agent\nconfiguration and deployment"]
    Metrics["CloudWatch Metrics"]
    Logs["CloudWatch Logs"]
    Insights["Logs Insights queries"]
    Dashboard["CloudWatch Dashboard"]
    Alarms["CloudWatch Alarms"]
    SNS["Amazon SNS notification topic"]
    Operator["Operator"]

    SSM --> Agent
    EC2 --> Agent
    Agent --> Metrics
    Agent --> Logs
    Logs --> Insights
    Metrics --> Dashboard
    Logs --> Dashboard
    Metrics --> Alarms
    Logs --> Alarms
    Alarms --> SNS --> Operator
```

An exported diagram may later be added under
[`docs/architecture/`](docs/architecture/).

## What Project 2 will deliver

- CloudWatch Agent deployment and configuration for the Project 1 workload.
- Collection of selected system metrics and Linux log data.
- CloudWatch Logs groups, retention choices, and Logs Insights queries.
- A dashboard that surfaces meaningful workload health signals.
- Alarms for agreed operational conditions and SNS-based notification.
- Terraform, validation steps, sanitised evidence, and production trade-offs.

The exact thresholds, log retention period, notification subscriber, and
remote-state arrangement will be chosen during planning and documented before
any AWS apply.

## Project boundary

| Project | Responsibility |
| --- | --- |
| Project 1 — Secure AWS Infrastructure Foundation | VPC, subnets, routing, private EC2, Systems Manager access, IAM baseline, secure S3, Terraform state |
| Project 2 — AWS Monitoring and Operational Automation | Metrics, logs, queries, dashboards, alarms, and notifications for the existing workload |
| Project 3 — CI/CD for Infrastructure | GitHub Actions, Terraform checks, plans, approvals, and controlled applies |

Project 2 will not redesign Project 1 networking, replace the workload, expose
SSH, or introduce CI/CD workflows.

## Project 1 dependency

Project 1 exposes the following Terraform outputs for this project:

- `vpc_id`
- `public_subnet_ids`
- `private_subnet_ids`
- `workload_security_group_id`
- `workload_instance_id`
- `archive_bucket_name`

See the [Project 1 handoff](docs/project-1-handoff.md) for the safe way to
retrieve them locally. Do not commit deployed resource IDs, credentials,
Terraform state, local `.tfvars` files, backend configuration, or saved plans.

## Repository layout

```text
docs/        Product requirements, decisions, architecture, handoff, evidence
terraform/   Project 2 infrastructure code (added after planning approval)
scripts/     Repeatable local validation helpers
```

## Roadmap

- [x] Establish an independent Project 2 repository and Project 1 handoff.
- [ ] Confirm monitoring signals, thresholds, retention, and notification path.
- [ ] Design Terraform state and least-privilege IAM approach.
- [ ] Implement CloudWatch collection, dashboard, alarms, and notifications.
- [ ] Validate alerts safely and record sanitised evidence.
- [ ] Hand the proven configuration to Project 3 for CI/CD automation.

## Cost awareness

Project 1 established a budget alert before deploying recurring-cost resources.
Project 2 will assess CloudWatch metrics, log ingestion, log retention, alarm,
and notification costs before applying monitoring resources. The chosen limits
and trade-offs will be documented with the implementation.

## License

Distributed under the [MIT License](LICENSE).
