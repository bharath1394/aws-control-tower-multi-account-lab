# AWS Control Tower Multi‑Account Landing Zone Lab

This repository demonstrates a **generic AWS Control Tower landing zone** with multi‑account strategy, OUs, guardrails, and IaC extensions. Perfect for DevOps/Cloud Engineers to showcase governance and security best practices.

## 🏗️ Architecture Overview

Follows AWS Well‑Architected Framework and Control Tower patterns:

Org Root
├── Core OU
│   ├── Log Archive Account
│   └── Audit Account
├── Security OU
│   └── Security Account
├── Infrastructure OU
│   ├── Networking Account
│   └── Shared Services Account
└── Workloads OU
├── Dev App Account
└── Prod App Account


- **Core**: Centralized logging (CloudTrail, Config, GuardDuty), audit.  
- **Security**: Security Hub, GuardDuty aggregation.  
- **Infrastructure**: Networking (Transit Gateway, shared VPC), shared services.  
- **Workloads**: Isolated app environments.  
*(Add a simple diagram using draw.io or Lucidchart, export as PNG)*

## 📋 OU Structure & Guardrails

| OU | Accounts | Key Guardrails | Purpose |
|----|----------|----------------|---------|
| Core | Log Archive, Audit | SCP: FullAccess, PreventRootUser | Logging, compliance |
| Security | Security | SCP: RestrictPublicS3 | Security tools aggregation |
| Infrastructure | Networking, Shared‑Svcs | SCP: RestrictEC2Regions | Networking, shared infra |
| Workloads | Dev‑App, Prod‑App | SCP: RequireEncryption, RestrictIAM | App isolation |

## 🛠️ Tools & IaC

- **AWS Control Tower** for landing zone baseline.  
- **Customizations for AWS Control Tower (CfCT)** for SCPs, detective controls.[web:92]  
- **Terraform** for account‑level extensions (e.g., enable GuardDuty, Security Hub).[web:79][web:82][web:91]  
- **Future**: CDK for networking, GitHub Actions for provisioning.

## 🚀 Quick Start

1. **Prerequisites**: AWS account with Organizations, Control Tower enabled (home region `ca-central-1`).  
2. Deploy Control Tower landing zone per [AWS docs](https://docs.aws.amazon.com/controltower/latest/userguide/landing-zone.html). [web:73]  
3. Apply CfCT configs from `cfct/` to customize accounts/OUs.  
4. Run Terraform examples from `terraform/` to bootstrap services.

## 📁 Repo Structure

├── README.md
├── docs/
│   ├── architecture.png
│   └── ou‑structure.md
├── cfct/                    # Customizations for AWS Control Tower
│   ├── manifest.yaml
│   └── guardrails.yaml
├── terraform/
│   ├── modules/
│   │   └── security‑hub/
│   └── environments/
│       ├── log‑archive/
│       └── security/
└── networking/              # Transit Gateway patterns



## What this demonstrates

- Multi‑account governance with OUs and SCPs.  
- Centralized logging and security services.  
- IaC for landing zone extensions.  
- Scalable, secure patterns for enterprise AWS.

## Contributing

Fork, create PRs with specific improvements!

---
**Author**: Bharath Onteddu| DevOps Engineer
