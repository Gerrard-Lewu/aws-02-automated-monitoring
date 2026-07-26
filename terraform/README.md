# Terraform

Terraform implementation starts after Project 2 planning confirms its state
strategy, monitoring signals, IAM permissions, log retention, alarm thresholds,
and SNS notification design.

Project 2 must use an isolated state key and must not read, modify, or overwrite
Project 1's state directly. Local backend configuration, `terraform.tfvars`,
state files, and saved plans remain ignored.
