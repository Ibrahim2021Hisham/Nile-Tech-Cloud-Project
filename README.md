# NileTech | Hybrid Cloud Migration & Disaster Recovery

**Project Author:** Ibrahim Hisham Alkhouly  
**Platform:** Microsoft Azure  
**Project Type:** Enterprise Cloud Migration & Hybrid Infrastructure

---

## 1. Project Overview

NileTech is an enterprise infrastructure migration lab simulating the transition of a manufacturing company's traditional on-premises environment into a Microsoft Azure hybrid cloud architecture.

The project focuses on building a governed Azure Landing Zone, implementing a secure Hub-and-Spoke network, assessing and migrating workloads using Azure Migrate, establishing hybrid connectivity, and implementing centralized monitoring, security, backup, and disaster recovery planning.

The solution demonstrates an end-to-end cloud infrastructure approach, balancing security, availability, operational efficiency, and cost optimization.

## 2. Architecture Diagram

The following diagram illustrates the overall NileTech infrastructure and its integration with Microsoft Azure services.

<p align="center">
  <img src="./niletech-architecture-target.drawio.png" alt="NileTech Azure Hybrid Cloud Architecture" width="100%"/>
</p>

## 3. Business Requirements

- Modernize the company's legacy infrastructure through Azure cloud adoption.
- Maintain secure connectivity between cloud and on-premises environments.
- Minimize service disruption during workload migration.
- Ensure reliable authentication and access to enterprise resources.
- Implement centralized monitoring, security, and backup.
- Establish a documented disaster recovery strategy.
- Optimize cloud resource consumption and operational costs.

## 4. Infrastructure Environment

The simulated on-premises environment consists of four Windows Server workloads hosted on a Hyper-V environment using nested virtualization.

| Server | Role | On-Premises IP |
|---|---|---|
| DC01 | Active Directory & DNS | 10.99.0.10 |
| SQL01 | Microsoft SQL Server | 10.99.0.20 |
| ERP01 | ERP Application (IIS) | 10.99.0.30 |
| FS01 | Enterprise File Server | 10.99.0.40 |

**Hybrid workload strategy:** Selected infrastructure workloads are migrated to Azure, while the ERP application and file server remain on-premises to demonstrate hybrid connectivity and resource integration.

## 5. Implementation Phases

### Phase 1 – Azure Landing Zone & Governance
- Organized Azure resources using dedicated Resource Groups and standardized tagging.
- Implemented Azure Policy for governance and compliance.
- Configured Microsoft Entra ID and Role-Based Access Control (RBAC).
- Established Azure Cost Management budgets and alerts.

### Phase 2 – Hub-and-Spoke Network Architecture
- Designed a centralized Hub-and-Spoke network topology.
- Separated production and management environments into dedicated Spoke networks.
- Configured Virtual Networks, subnets, and VNet peering.
- Implemented Network Security Groups (NSGs) and routing controls.
- Applied network segmentation and least-privilege access principles.

### Phase 3 – On-Premises Infrastructure Simulation
- Deployed a Hyper-V host using nested virtualization.
- Created the simulated enterprise environment with Windows Server workloads.
- Configured internal networking and connectivity between workloads.

### Phase 4 – Azure Migrate & Assessment
- Established the Azure Migrate project.
- Performed workload discovery and assessment.
- Evaluated migration readiness and infrastructure requirements.
- Developed migration waves and a workload migration strategy.

### Phase 5 – Workload Migration
- Prepared the migration environment and replication process.
- Executed workload replication using Azure Migrate.
- Performed test migrations to validate workload functionality.
- Planned and executed production cutover for selected workloads.
- Validated migrated services and data integrity.

### Phase 6 – Hybrid Cloud Connectivity
- Designed and implemented Site-to-Site VPN connectivity.
- Configured Azure VPN Gateway and on-premises RRAS.
- Established secure communication between Azure and on-premises networks.
- Validated cross-environment application, database, and domain connectivity.

### Phase 7 – Operations & Monitoring
- Integrated Azure Monitor for infrastructure monitoring and alerting.
- Configured Log Analytics for centralized log collection and analysis.
- Integrated Azure Arc for centralized management of hybrid servers.
- Established operational visibility across cloud and on-premises resources.

### Phase 8 – Cloud Security
- Integrated Microsoft Defender for Cloud.
- Applied identity and access management best practices.
- Implemented network security and resource protection controls.
- Reviewed security posture and infrastructure configurations.

### Phase 9 – Backup & Recovery
- Configured Recovery Services Vault.
- Integrated Azure Backup for workload protection.
- Established backup policies and retention considerations.
- Performed backup and restore validation.

### Phase 10 – Disaster Recovery Strategy
- Designed a disaster recovery architecture using Azure Site Recovery (ASR).
- Defined recovery sequences and workload dependencies.
- Established Recovery Time Objective (RTO) and Recovery Point Objective (RPO) targets.
- Documented recovery procedures and failover planning.

### Optional Extension – Azure Front Door
- Evaluated Azure Front Door with Web Application Firewall (WAF) for global application delivery and edge security.

## 6. Availability & Disaster Recovery Objectives

The following targets define the intended recovery objectives for the business workloads.

| Workload | Availability Target | RTO | RPO |
|---|---|---|---|
| ERP System | 99.9% | 2 Hours | 30 Minutes |
| SQL Database | Business-critical | 1 Hour | 15 Minutes |
| File Services | Business-critical | 4 Hours | 1 Hour |

*Note: These are design targets, not measured production SLA or demonstrated ASR recovery results.*

## 7. Technologies & Azure Services

| Category | Technologies |
|---|---|
| Cloud Platform | Microsoft Azure |
| Identity & Governance | Microsoft Entra ID, RBAC, Azure Policy |
| Networking | VNet, Hub-and-Spoke, VNet Peering, NSG, VPN Gateway, RRAS |
| Migration | Azure Migrate |
| Virtualization | Hyper-V, Nested Virtualization |
| Hybrid Management | Azure Arc |
| Monitoring | Azure Monitor, Log Analytics |
| Security | Microsoft Defender for Cloud |
| Backup | Azure Backup, Recovery Services Vault |
| Disaster Recovery | Azure Site Recovery |
| Edge Security | Azure Front Door, WAF (Optional) |
| Automation & Management | Azure CLI, PowerShell |

## 8. Key Learning Outcomes

- Designing and governing enterprise-scale Azure infrastructure.
- Implementing secure Hub-and-Spoke network architectures.
- Understanding workload discovery, assessment, and migration strategies.
- Building hybrid cloud connectivity using Site-to-Site VPN.
- Managing cloud and on-premises resources through centralized operations.
- Implementing backup, recovery, and disaster recovery strategies.
- Balancing cloud security, availability, and cost optimization.

---

**Project:** NileTech – Hybrid Cloud Migration & Disaster Recovery  
**Author:** Ibrahim Hisham Alkhouly
