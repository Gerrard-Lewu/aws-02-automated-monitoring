# Source Notes and AWS Translation

This project begins from the author's cloud-engineering roadmap notes. The
original notes describe an automated monitoring and alerting pipeline connected
to the virtual machine from Project 1, with queries for CPU spikes, failed
login attempts, and disk-usage trends.

The portfolio is AWS-only, so the concepts map as follows:

| Original concept | AWS implementation planned for Project 2 |
| --- | --- |
| VM from Project 1 | Private Amazon Linux EC2 instance |
| Azure Monitor | Amazon CloudWatch |
| Log Analytics workspace | CloudWatch Logs and CloudWatch Logs Insights |
| KQL queries | CloudWatch Logs Insights queries |
| Logic App notification | Amazon SNS notification topic and subscription |
| Alert rules | CloudWatch alarms and metric filters where appropriate |

The business scenario remains the same: monitoring should run continuously so
an engineer is involved when a meaningful condition requires attention, rather
than repeatedly checking an instance by hand.

The notes are retained as intent. Specific AWS services, alert thresholds,
retention, and notification details will be chosen deliberately during planning
and recorded in this repository.
