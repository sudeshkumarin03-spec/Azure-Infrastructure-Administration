# Azure-Infrastructure-Administration
This project covers the day-to-day administration of Microsoft Azure environments, with an emphasis on reliable services, controlled access, recoverability, and secure operations. It provides a framework for managing Windows and Linux virtual machines and their supporting services, responding to incidents, and maintaining infrastructure over time.
Project overview

This project covers the day-to-day administration of Microsoft Azure environments, with an emphasis on reliable services, controlled access, recoverability, and secure operations. It provides a framework for managing Windows and Linux virtual machines and their supporting services, responding to incidents, and maintaining infrastructure over time.

## Responsibilities

### Compute and core infrastructure

- Provision and administer Windows and Linux Azure Virtual Machines.
- Manage VM configuration, availability, operating system maintenance, and resource usage.
- Administer Virtual Networks (VNets), subnets, Network Security Groups (NSGs), and network rules.
- Manage Storage Accounts, access settings, and connectivity to dependent workloads.

### Identity and access management

- Administer Microsoft Entra ID users, groups, and identity settings.
- Assign Azure role-based access control (RBAC) roles according to job responsibilities and least-privilege principles.
- Review access permissions and support controlled onboarding, role changes, and offboarding.

### Backup and disaster recovery

- Configure and maintain Azure Backup and Recovery Services vaults.
- Monitor backup jobs, investigate failures, and support restore operations.
- Maintain Azure Site Recovery configurations and support recovery planning and failover activities.

### Monitoring and operations

- Use Azure Monitor to review metrics, alerts, and resource health.
- Query and analyze operational data in Log Analytics workspaces.
- Review alerts and logs to identify service degradation, capacity concerns, and recurring issues.

### Troubleshooting and incident response

- Diagnose VM availability, boot, performance, and guest operating system issues.
- Investigate network routing, DNS, firewall rules, NSG rules, and connectivity failures.
- Troubleshoot storage access, configuration, and service connectivity issues.
- Document findings, corrective actions, and follow-up recommendations.

### Security and maintenance

- Implement and review Azure security policies and policy assignments.
- Use Microsoft Defender for Cloud recommendations to identify and address security risks.
- Coordinate operating system patching, upgrades, and routine infrastructure maintenance.
- Validate service health and access after maintenance activities.

## Operational workflow

1. **Assess:** Review the request, affected resources, dependencies, and operational impact.
2. **Plan:** Identify the required change, access scope, backup or recovery considerations, and rollback approach.
3. **Implement:** Apply the approved configuration or remediation using Azure Portal, Azure CLI, PowerShell, or automation where appropriate.
4. **Validate:** Confirm resource health, connectivity, monitoring, and expected user or workload access.
5. **Document:** Record the change, outcome, and any follow-up actions.

## Example repository structure

```text
.
├── README.md
├── docs/
│   ├── architecture.md
│   ├── operations-runbook.md
│   └── troubleshooting.md
├── scripts/
│   ├── powershell/
│   └── azure-cli/
└── diagrams/
```

## Suggested evidence to add

To make this repository demonstrate your own work, add sanitized examples such as:

- A sample Azure architecture diagram.
- A VM provisioning or inventory script.
- A monitoring and alerting example.
- A backup verification or restore runbook.
- A network troubleshooting case study.
- A patching and maintenance checklist.

Do not commit passwords, access tokens, private keys, subscription identifiers, personal data, or confidential organization details. Use placeholders in examples and sanitize screenshots and logs.

## Tools and services

- Microsoft Azure
- Azure Virtual Machines, Virtual Network, Network Security Groups, and Storage Accounts
- Microsoft Entra ID and Azure RBAC
- Azure Backup, Recovery Services vaults, and Azure Site Recovery
- Azure Monitor and Log Analytics
- Microsoft Defender for Cloud
- Azure Portal, Azure CLI, and Azure PowerShell

## About

This README can serve as the landing page for an Azure infrastructure administration portfolio repository. Expand it with implementation examples and documentation that reflect your own experience.
