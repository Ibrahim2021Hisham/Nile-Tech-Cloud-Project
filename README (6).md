# NileTech Hybrid Cloud Migration and DR

**Prepared by:** Ibrahim Hisham Alkhouly

## Overview
NileTech is a lab company scenario: four Windows servers on a simulated on-premises Hyper-V site are to be moved to Microsoft Azure over a hub-spoke network, with hybrid connectivity, monitoring, security, backup and a disaster recovery design.

## Architecture

![NileTech target architecture](architecture.png)

*Target design: hub-spoke network, simulated on-premises site, monitoring, backup and disaster recovery.*

## Requirements

### Business requirements
- Move the ERP workloads to Azure with minimal downtime.
- Keep users and servers able to authenticate against the company domain.
- Protect data with backup and a documented recovery procedure.
- Control cost: deallocate or delete resources when idle.

### Functional requirements
- Hub-spoke network with segmented subnets, NSGs and route tables.
- Discovery, assessment and wave planning with Azure Migrate.
- Migration of DC01, SQL01, ERP01 and FS01.
- Site-to-Site VPN between Azure and the on-premises site.
- Central monitoring, security posture and backup with tested restore.

### Non-functional requirements
- Availability target: 99.9% for the ERP system.
- RTO / RPO targets: database 1 h / 15 min, application 2 h / 30 min, files 4 h / 1 h.
- No public IP on workload servers; least-privilege access.

### Prerequisites
- Azure subscription with permission to create resources, policies and role assignments.
- Allowed region (primary: Spain Central) and enough vCPU quota (this lab has 6).
- A VM size that supports nested virtualization for the Hyper-V host.
- Windows Server and SQL Server installation media or evaluation licences.
- Azure Cloud Shell or Azure CLI.

## Environment
| Server | Role | On-premises IP |
|---|---|---|
| DC01 | Active Directory, DNS | 10.99.0.10 |
| SQL01 | SQL Server | 10.99.0.20 |
| ERP01 | ERP web application (IIS) | 10.99.0.30 |
| FS01 | File server | 10.99.0.40 |

## Project plan
| Phase | Scope |
|---|---|
| 1 Landing Zone | Create resource groups; Apply policies, RBAC and budget |
| 2 Network | Hub-spoke networks and subnets; Peerings, NSGs and route tables |
| 3 On-premises simulation | Hyper-V host with internal NAT network; Build DC01, SQL01, ERP01 and FS01 |
| 4 Discovery and assessment | Azure Migrate project and CSV import; Business case and assessment; Migration wave planning |
| 5 Migration | Migrate DC01 and SQL01; Migrate ERP01 and FS01; validate data |
| 6 Hybrid VPN | Remove hub-to-onprem peering; gateway public IP; VPN gateway, host NSG and RRAS; Local network gateway, connection, routes, DNS; Test ERP01 to DC01 and SQL01 |
| 7 Monitoring and logs | Azure Arc, Log Analytics, Azure Monitor |
| 8 Security | Defender for Cloud, storage TLS, admin password change |
| 9 Backup and restore | Recovery Services vault, backup and restore test |
| 10 Front Door | Front Door with WAF |

## Documents
- `NileTech_Phased_Project_Plan.pdf`
- `NileTech_DR_Runbook.pdf` (design procedure)

## Lessons learned
- Run guest configuration with PowerShell Direct (`Invoke-Command -VMName`), or it can land on the host.
- An assessment from CSV data without performance figures gives unreliable sizing.
- Never put passwords in scripts, documents or chats.
