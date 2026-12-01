# Cloud-Based Disaster Recovery Solutions for Enterprises

A multi-region **Cloud Disaster Recovery (DR)** engineering project designed on Amazon Web Services (AWS) across **US East (`us-east-1`)** and **US West (`us-west-2`)**. It combines a focused, deployable AWS CloudFormation + Route 53 + SSM architecture (`live_demo/`) with an interactive web dashboard, CLI failover/failback simulator, and automated verification suite (`simulation/`, `cloudformation/`, `lambda/`, `failback_automation/`, `chaos_engineering/`).

> **Important Distinction (Live AWS vs. Local Simulation):**
> - **[`live_demo/`](live_demo/README.md)** contains the focused, real AWS CloudFormation templates and PowerShell orchestration scripts for cross-region EC2/Apache web servers, private versioned S3 backup buckets, AWS Systems Manager commands, and Route 53 HTTP health-check DNS failover. Deploying it requires valid AWS credentials, a delegated domain/subdomain, and incurs AWS charges.
> - **Simulation & Architecture Prototypes** ([`simulation/`](simulation/dr_dashboard.html), [`cloudformation/`](cloudformation/primary_region.yaml), [`lambda/`](lambda/lambda_failover_handler.py), [`failback_automation/`](failback_automation/reverse_delta_sync.py), [`chaos_engineering/`](chaos_engineering/chaos_monkey_dr.py)) run locally to demonstrate end-to-end RPO/RTO concepts, reverse transaction sync, and fault-injection workflows without billing an AWS account. Their metrics are simulated unless verified against a live AWS deployment.

---

## Team Members
**Department of Computer Science and Engineering — Thapar Institute of Engineering & Technology, Patiala**

| Name | Roll Number | Focus Area |
| :--- | :--- | :--- |
| **Pujan Patel** | `1024030278` | Multi-Region CloudFormation IaC, Lambda Failover & Verification Suite |
| **Sahibnoor Singh** | `1024030251` | Live AWS Deployment (`live_demo/`), S3 Backup Automation & RDS Snapshots |
| **Yaksh** | `1024030280` | Reverse Delta-Sync Prototype, Chaos Drill Engine & Interactive Dashboard |

---

## Problem Statement & Objectives
* **Problem:** Regional cloud outages, network disruptions, and database failures can halt enterprise services, costing organizations thousands of dollars per minute. Running full Active-Active duplicate infrastructure across regions doubles compute expenditure, while manual backup-and-restore fails modern Recovery Time Objectives (RTO).
* **Objectives:**
  1. Provision reproducible dual-region AWS infrastructure using CloudFormation (`us-east-1` Primary & `us-west-2` Recovery).
  2. Monitor service health via HTTP `/health` probes in Amazon Route 53 and redirect DNS queries automatically during primary service outages.
  3. Maintain versioned, AES-256 encrypted S3 backup storage across regions and explore RDS Multi-AZ / snapshot replication strategies.
  4. Provide an interactive browser dashboard and CLI verification harness to demonstrate failover, recovery-side writes, reverse reconciliation, and failback clearly.

---

## System Architecture Overview

```mermaid
flowchart TB
    User["Global Clients / Browser"] --> Resolver["DNS Resolver"]
    Resolver --> R53["Amazon Route 53 Hosted Zone\nActive-Passive Failover A Records (TTL: 60s)"]

    subgraph Primary["Primary Region: AWS us-east-1 (N. Virginia)"]
        P_EC2["EC2 Web Server (t3.micro)\nApache httpd + /health endpoint"]
        P_S3["S3 Backup Bucket\nVersioned + AES-256 Encrypted"]
        P_RDS["(Extended IaC) RDS MySQL 8.0\nMulti-AZ db.t3.micro"]
    end

    subgraph Recovery["Recovery Region: AWS us-west-2 (Oregon)"]
        R_EC2["Standby EC2 Server (t3.micro)\nApache httpd + /health endpoint"]
        R_S3["S3 Backup Bucket\nVersioned + AES-256 Encrypted"]
        R_RDS["(Extended IaC) RDS Read Replica\nCross-Region Snapshot"]
    end

    R53 -- "PRIMARY (Healthy)" --> P_EC2
    R53 -. "SECONDARY (Failover when Primary /health fails x3)" .-> R_EC2
    P_EC2 --> P_S3
    R_EC2 --> R_S3
    P_RDS -. "Async Snapshot / Replication Prototype" .-> R_RDS
```

---

## Repository Structure

```text
cloud-dr-solution-enterprises/
│
├── live_demo/                        # Real AWS EC2 + Route 53 + SSM + S3 Deployment
│   ├── regional.yaml                 # VPC, Subnet, IGW, SG, EC2 (Apache + SSM), EIP, S3
│   ├── dns.yaml                      # Route 53 HostedZone, /health checks, Failover A records
│   ├── demo.ps1                      # Deploy, inspect, stop-primary, start-primary CLI script
│   ├── test_local.ps1                # Offline mocked AWS CLI workflow verification
│   └── README.md                     # Prerequisites, cost warning, deployment & cleanup guide
│
├── simulation/                       # Local Interactive Demonstrations
│   ├── dr_dashboard.html             # Visual failover/failback web dashboard
│   └── simulate_dr.py                # Terminal CLI end-to-end DR simulation
│
├── cloudformation/                   # Extended Multi-Tier IaC Templates (EC2 + RDS + S3)
│   ├── primary_region.yaml
│   └── dr_region.yaml
│
├── backup_automation/                # Backup & Snapshot Scripts
│   ├── backup_to_s3.sh
│   ├── backup_manager.py
│   └── rds_snapshot_dr.sh
│
├── lambda/                           # Serverless Failover Handler Prototype
│   └── lambda_failover_handler.py
│
├── failback_automation/              # Post-Outage Delta Reconciliation Prototypes
│   ├── reverse_delta_sync.py
│   └── failback_orchestrator.sh
│
├── networking/                       # Route 53 Routing Template Prototype
│   └── route53_advanced_routing.yaml
│
├── monitoring/                       # Canary Monitoring Prototype
│   └── cloudwatch_canary.py
│
├── chaos_engineering/                # Fault Injection Simulation Suite
│   ├── chaos_monkey_dr.py
│   └── chaos_resilience_report.json
│
├── alerting/                         # Alerting & Sample Post-Mortem
│   ├── notification_service.py
│   └── incident_post_mortem.md
│
├── database/
│   └── seed_enterprise_data.sql
│
├── verify_dr_solution.py             # 12-point automated local verification suite
├── PROJECT_REPORT.md                 # Evaluation guide & honest scope breakdown
├── open_dashboard.bat                # Windows 1-click launcher for web dashboard
├── run_dashboard.bat                 # Windows launcher for web dashboard
└── run_simulation.bat                # Windows launcher for CLI simulator
```

---

## Quickstart & Usage

### 1. Live AWS Deployment & Failover Drill (`live_demo/`)
Follow [live_demo/README.md](live_demo/README.md) carefully (requires an AWS account with CloudFormation, EC2, IAM, S3, Route 53, and SSM permissions, plus a delegated domain):

```powershell
cd live_demo
aws sts get-caller-identity

# 1. Deploy Primary (us-east-1) and Recovery (us-west-2) stacks
.\demo.ps1 -Action deploy-regions

# 2. Deploy Route 53 Health Checks & Failover A Records
.\demo.ps1 -Action deploy-dns -DomainName dr.example.com
.\demo.ps1 -Action status

# 3. Trigger failover drill via SSM (stops Apache on primary) & restore
.\demo.ps1 -Action stop-primary
.\demo.ps1 -Action start-primary
```

**Offline Mocked AWS Validation (No AWS credentials needed):**
```powershell
powershell -ExecutionPolicy Bypass -File .\live_demo\test_local.ps1
```

---

### 2. Interactive Local Dashboard & Verification Suite
Open [`simulation/dr_dashboard.html`](simulation/dr_dashboard.html) in any browser (or double-click `run_dashboard.bat`) to step through:
1. **Trigger outage** (Primary marked unavailable, Route 53 shifts lookup to Recovery)
2. **Place example order** (Simulate recovery-side writes waiting to sync)
3. **Copy to primary** (Reconcile recovery-side transactions after primary restoration)
4. **Fail back** (Return DNS routing to Primary and reset Recovery to Standby)

Run the terminal simulator and local verification harness:
```bash
python simulation/simulate_dr.py
python verify_dr_solution.py
```

---

## Documentation
- **[`live_demo/README.md`](live_demo/README.md):** Full live AWS deployment prerequisites, DNS delegation steps, manual S3 backup command, and billable resource cleanup instructions.
- **[`PROJECT_REPORT.md`](PROJECT_REPORT.md):** File-by-file breakdown distinguishing verified AWS deployment scripts from local simulation prototypes.
