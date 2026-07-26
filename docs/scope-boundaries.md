# Portfolio Scope Boundaries

| Project | Owns | Does not own |
| --- | --- | --- |
| Project 1 | Terraform foundation, VPC, private compute, IAM baseline, secure storage, remote state | Monitoring, dashboards, alarms, CI/CD |
| Project 2 | CloudWatch metrics and logs, queries, dashboards, alarms, SNS notifications | Core network and workload redesign, CI/CD |
| Project 3 | GitHub Actions, Terraform checks, plans, approvals, controlled applies | Monitoring design and foundational architecture |

The projects are sequential. Project 2 consumes the Project 1 workload through
a documented interface; it does not copy Project 1 Terraform modules or state.
