# PRD — Project 2: AWS Monitoring and Operational Automation

## Purpose

Build an AWS-native monitoring layer for the private Amazon Linux EC2 workload
deployed by Project 1. The project will convert server activity into useful
metrics, logs, dashboards, alarms, and operator notifications.

## Business problem

A small company cannot rely on an engineer manually checking systems around
the clock. Without a central view of resource health and a prompt alert path,
capacity or access issues can go unnoticed until they affect users or delay
response.

## Goals

- Collect selected host metrics and Linux logs from the existing private EC2
  workload without adding public administration access.
- Surface CPU pressure, disk-usage trends, and failed-login activity through
  AWS-native observability services.
- Provide a dashboard and documented Logs Insights queries that make routine
  diagnosis repeatable.
- Create alarms that notify an operator through Amazon SNS when agreed
  thresholds are crossed.
- Define monitoring as Terraform and document validation and production
  trade-offs.

## Scope

### In scope

- CloudWatch Agent configuration and deployment through existing Systems
  Manager access.
- CloudWatch metrics, log groups, retention, Logs Insights queries, dashboards,
  alarms, and SNS notification wiring.
- IAM permissions strictly needed by the monitoring components.
- Terraform configuration, local validation, architecture documentation, and
  sanitised deployment evidence.

### Out of scope

- Rebuilding the VPC, subnets, NAT Gateway, private EC2 workload, or S3
  foundation from Project 1.
- Application instrumentation, distributed tracing, or a multi-service
  observability platform.
- GitHub Actions, automated Terraform applies, approval gates, and OIDC
  federation; these belong to Project 3.
- Automated remediation that changes infrastructure or the workload. This
  project notifies an operator; response automation can be a future extension.

## Users

- A cloud engineer who needs a concise operational view of the workload.
- A reviewer assessing AWS monitoring, Terraform, alerting, and troubleshooting
  judgment.

## Project 1 dependency

The Project 1 workload must remain deployed, private, and online in Systems
Manager. Project 2 will use the documented handoff outputs as inputs and will
not embed the originating AWS account values in committed files.

## Functional requirements

1. The existing EC2 workload sends agreed host metrics and selected Linux logs
   to CloudWatch without receiving a public IP or an inbound security-group
   rule.
2. CloudWatch retains collected logs for a deliberately chosen period.
3. Logs Insights queries identify failed-login events and support basic
   troubleshooting.
4. A CloudWatch dashboard presents the agreed health signals.
5. Alarms evaluate defined conditions such as sustained CPU use, disk pressure,
   and failed-login activity.
6. Alarm state changes invoke an SNS notification topic with a confirmed
   subscriber before validation is considered complete.
7. Terraform validation and tests run without creating AWS resources; each
   production apply is preceded by a reviewed Terraform plan.

## Success criteria

- The workload continues to be managed through Systems Manager only.
- A safe test demonstrates delivery of metrics and logs to CloudWatch.
- The dashboard, queries, and alarms display expected data or state changes.
- A test notification reaches the confirmed subscriber.
- Documentation explains the selected signals, thresholds, retention, costs,
  security decisions, and production improvements.
- Project 1 resources remain unchanged apart from explicitly approved IAM or
  Systems Manager integration required for monitoring.

## Decisions to make during planning

- Which metrics require the CloudWatch Agent versus native EC2 metrics.
- Exact alarm thresholds, evaluation windows, and missing-data treatment.
- Log sources, log-group naming, and retention period.
- SNS subscriber and notification format.
- Project 2 Terraform remote-state key and its relationship to Project 1 state.
- Whether the archive bucket is used for diagnostic exports, and under what
  lifecycle and access controls.

## Delivery phases

1. **Planning and inputs:** confirm signals, cost limits, Project 1 handoff,
   and state strategy.
2. **Collection:** implement IAM, Systems Manager deployment, CloudWatch Agent,
   metrics, and log groups.
3. **Visibility and alerting:** add queries, dashboard, alarms, SNS, and safe
   alarm tests.
4. **Handoff:** record evidence, production trade-offs, and the interface for
   Project 3.
