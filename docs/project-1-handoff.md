# Project 1 Handoff

## Dependency contract

Project 2 builds on the completed Secure AWS Infrastructure Foundation in
[`aws-01-secure-infrastructure`](https://github.com/Gerrard-Lewu/aws-01-secure-infrastructure).
The Project 1 pull request was merged into `main`; Project 2 should treat its
network and workload design as frozen unless a separate change is deliberately
approved.

## Inputs provided by Project 1

| Terraform output | Project 2 use |
| --- | --- |
| `vpc_id` | Associate monitoring-related resources with the existing network when needed. |
| `public_subnet_ids` | Reference only; Project 2 does not create new public workload access. |
| `private_subnet_ids` | Confirm the private workload context. |
| `workload_security_group_id` | Verify that monitoring does not add inbound access. |
| `workload_instance_id` | Target Systems Manager and CloudWatch monitoring configuration. |
| `archive_bucket_name` | Potential future diagnostic-export destination, subject to an explicit design decision. |

## Retrieve inputs locally

Run this only on the workstation that already has Project 1's ignored backend
configuration and authorised AWS credentials:

```powershell
Set-Location 'C:\Users\DellUser\Documents\Projects\cloud_engineering_portfolio\Project 1 - aws_01_secure_infrastructure\terraform'
terraform output
```

Use the values locally during Project 2 planning or supply them through ignored
configuration. Do not copy them into this repository, tickets, screenshots, or
public documentation. Project 2 will decide whether to pass inputs as local
variables or read an isolated remote-state key; it will never share or overwrite
Project 1 state.

## Operating assumptions carried forward

- AWS region: `af-south-1`.
- The workload is an Amazon Linux 2023 `t3.micro` in the first private subnet.
- The instance has no public IP or SSH key pair and requires IMDSv2.
- Systems Manager is the approved administration path.
- The workload security group has no ingress rules and development-environment
  HTTPS egress for Systems Manager and package access.
- Project 1 uses a two-AZ network layout with one NAT Gateway as a deliberate
  portfolio cost/availability trade-off.

## Required protections

Project 2 must preserve the controls above. In particular, it must not open
inbound SSH, attach a public IP, modify routing, or add CI/CD workflows. Any
new IAM permission or Systems Manager action must be documented and limited to
the monitoring purpose.
