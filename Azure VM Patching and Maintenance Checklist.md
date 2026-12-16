# Azure VM Patching and Maintenance Checklist

A practical checklist for planning, executing, and validating routine maintenance on Windows and Linux Azure VMs. Tailor it to your change process and application recovery requirements.

## 1. Prepare

- [ ] Confirm change approval, maintenance window, workload owner, and user communications.
- [ ] Inventory target VMs, operating systems, environment tier, dependencies, and availability design.
- [ ] Review update assessment results and classify security, critical, and other updates.
- [ ] Confirm Azure Update Manager can assess and manage each target; resolve agent, connectivity, or permission gaps.
- [ ] Review the current patch orchestration setting and scheduled maintenance configuration. Confirm schedule assignment and update scope.
- [ ] Check application health, current alerts, capacity, and known issues before patching.
- [ ] Confirm a recent usable backup or recovery point, and identify the restore owner and rollback decision path.
- [ ] Check free disk space, pending reboot state, maintenance window length, and update prerequisites.
- [ ] For clustered or redundant systems, patch in controlled batches and preserve service capacity. Avoid patching all redundant nodes at once.
- [ ] Confirm contacts, escalation path, and the criteria for pause, rollback, or emergency escalation.

## 2. Execute

- [ ] Start with a representative non-production or low-risk batch where available.
- [ ] Apply updates through the approved management method, such as Azure Update Manager and its maintenance configuration.
- [ ] Track deployment status, affected machines, update results, and reboot outcomes.
- [ ] Observe workload health and availability between batches; pause if agreed thresholds are breached.
- [ ] Record failed updates and capture the relevant error details for follow-up.

## 3. Validate

- [ ] Confirm each VM is reachable and reports the expected power and health state.
- [ ] Confirm update assessment reflects the expected post-patch state; identify remaining or failed updates.
- [ ] Verify required services, application endpoints, scheduled tasks, and critical dependencies.
- [ ] Review Azure Monitor alerts, guest logs, and service health for regressions.
- [ ] Confirm cluster membership, load balancer/backend health, and workload capacity where applicable.
- [ ] Obtain application owner confirmation before closing the maintenance change.

## 4. Close and improve

- [ ] Record patch date, VM scope, update result, reboot status, exceptions, and evidence reference.
- [ ] Assign failed or deferred updates to an owner with a due date and risk disposition.
- [ ] Update the asset or maintenance record and communicate completion.
- [ ] Review recurring failures and adjust schedules or runbooks where appropriate.

## Scheduling notes

Azure Update Manager supports recurring schedules through maintenance configurations for guest OS updates. Confirm machine prerequisites and the patch orchestration setting before relying on a schedule; verify that the schedule targets the intended machines and update classifications. For current portal steps and limitations, see [Schedule recurring updates with Azure Update Manager](https://learn.microsoft.com/en-us/azure/update-manager/scheduled-patching).

## Maintenance flow

```mermaid
flowchart LR
    Assess[Assess updates and risk] --> Approve[Approve window and scope]
    Approve --> Protect[Confirm recovery point and rollback plan]
    Protect --> Pilot[Patch pilot or first batch]
    Pilot --> Validate[Validate VM and application health]
    Validate --> More{More batches?}
    More -- Yes --> Batch[Patch next controlled batch]
    Batch --> Validate
    More -- No --> Close[Record results and close change]
```

## Change record template

| Field | Value |
| --- | --- |
| Change ID / window | `<value>` |
| Scope | `<VMs / rings / environment>` |
| Update source and classifications | `<value>` |
| Backup / recovery point | `<timestamp / reference>` |
| Result and reboot status | `<value>` |
| Validation owner / outcome | `<value>` |
| Exceptions and follow-up | `<owner / due date>` |
