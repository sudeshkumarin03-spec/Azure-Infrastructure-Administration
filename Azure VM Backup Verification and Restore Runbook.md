# Azure VM Backup Verification and Restore Runbook

A repeatable process for checking Azure VM backup health and practicing recovery. This is a reference runbook; confirm recovery objectives, permissions, and change controls for the target environment before use.

## Scope and recovery targets

Record these details before the exercise:

- Protected VM and workload owner: `<name / team>`
- Recovery point objective (RPO): `<maximum acceptable data loss>`
- Recovery time objective (RTO): `<target time to restore service>`
- Recovery Services vault and backup policy: `<vault / policy>`
- Approved test window and isolated target resource group/VNet: `<details>`
- Application validation owner and test steps: `<details>`

## Backup verification

1. In the Recovery Services vault, inspect the protected VM under **Backup items** and confirm protection is active and the expected policy is associated.
2. Review **Backup Jobs** for recent scheduled jobs. Investigate failed or completed-with-warning jobs; confirm the latest successful recovery point meets the intended RPO.
3. Open the VM's recovery point list and verify that points exist across the required retention period. Check the backup policy, retention, vault storage redundancy, and any relevant networking or encryption dependencies.
4. Confirm the team has the permissions needed to restore into the planned target scope. Ensure the destination has capacity and the required VM SKU, subnet, DNS, secrets, and dependent services.
5. Record verification time, recovery point timestamp, job status, and any exceptions.

## Test restore (isolated recovery)

1. Open the vault and choose the protected VM's restore/recovery workflow.
2. Select a recovery point appropriate for the test and confirm its timestamp.
3. Choose **Create new** for a test VM or **Restore disks** when a custom build is required. Prefer an isolated resource group and VNet. Avoid replacing disks on a production VM during a drill.
4. Review target region, VM name, network access, disk choices, encryption dependencies, and the effect of restored configuration before starting the job.
5. Start the restore and monitor the restore job to completion. Capture job ID, start/end time, and result.
6. Validate the restored system against the workload owner's checks: OS boots, expected data is present, services start, and required dependencies work. Keep network access restricted during validation.
7. Compare actual recovery time and data point with the RTO/RPO targets. Record gaps and remediation actions.
8. After owner approval, remove temporary resources according to retention and change policy. Retain evidence that is safe to store; sanitize identifiers before publishing.

## Recovery decision notes

- **Create a new VM:** useful for isolated recovery and drills; validate network/security settings before allowing production traffic.
- **Restore disks:** useful when VM configuration must be customized; use the generated template or approved deployment process to create the replacement VM.
- **Replace existing disks:** high impact. Confirm the target, recovery point, approvals, and rollback plan before proceeding.

Azure Backup restore options and steps vary by VM configuration, recovery-point tier, region, encryption, and disk setup. Consult the Microsoft restore guide for the exact workflow and limitations: [Restore Azure VMs using Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms).

## Exercise flow

```mermaid
flowchart LR
    Policy[Confirm policy and RPO/RTO] --> Jobs[Review backup jobs]
    Jobs --> Points[Confirm recovery point]
    Points --> Isolated[Restore to isolated target]
    Isolated --> Validate[Validate OS, data, and service]
    Validate --> Record[Record time, result, and gaps]
    Record --> Cleanup[Approved cleanup]
```

## Evidence record

| Field | Value |
| --- | --- |
| VM / workload | `<value>` |
| Recovery point timestamp | `<UTC timestamp>` |
| Backup job status | `<status / job ID>` |
| Restore option and target | `<new VM / disks; isolated scope>` |
| Restore duration | `<duration>` |
| Validation result | `<pass / issues>` |
| RPO / RTO result | `<met / gap>` |
| Follow-up owner and due date | `<owner / date>` |
