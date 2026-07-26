# Architecture Overview

Project 2 adds an observability path around the existing private workload.
Systems Manager provides the managed channel used to install or configure the
CloudWatch Agent; the workload remains private and no inbound administration
ports are introduced.

```mermaid
flowchart TB
    subgraph Foundation["Project 1 foundation"]
        EC2["Private EC2 workload"]
        SSM["AWS Systems Manager"]
    end
    subgraph Monitoring["Project 2 monitoring"]
        CW["Amazon CloudWatch\nmetrics and logs"]
        Q["Logs Insights queries"]
        D["Dashboard"]
        A["Alarms"]
        N["Amazon SNS"]
    end
    SSM --> EC2
    EC2 --> CW
    CW --> Q
    CW --> D
    CW --> A --> N
```

The detailed Terraform architecture will be added after monitoring decisions
are approved.
