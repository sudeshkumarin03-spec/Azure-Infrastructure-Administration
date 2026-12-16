# Azure Monitoring and Alerting

A reference implementation outline for collecting Azure infrastructure signals, detecting issues, and routing actionable alerts to responders.

> **Portfolio note:** This is a conceptual example. It does not represent a live Azure deployment. Adapt the signals, thresholds, retention, and routing to your service objectives and environment.

## Architecture

![Azure monitoring and alerting architecture](images/azure-monitoring-architecture.svg)

### Signal flow

```mermaid
flowchart LR
    VM[Azure VMs] -->|Platform metrics| AM[Azure Monitor]
    VM -->|Guest OS logs and counters| AMA[Azure Monitor Agent]
    DCR[Data Collection Rule] --> AMA
    AMA --> LAW[Log Analytics workspace]
    Activity[Azure Activity Log] --> AM
    AM --> MR[Metric and activity log alert rules]
    LAW --> LR[Log search alert rules]
    MR --> AG[Action Group]
    LR --> AG
    AG --> Notify[Email, SMS, webhook, or automation]
    Notify --> Team[Operations responder]
    Team -->|Investigate and remediate| VM
```

- **Platform metrics** are available for many Azure resources and can be used by metric alert rules.
- **Guest OS telemetry** requires an appropriate collection configuration, commonly Azure Monitor Agent (AMA) with a Data Collection Rule (DCR), routed to a Log Analytics workspace.
- **Activity Log** alerts can detect subscription or resource control-plane events.
- **Action Groups** define notification and automation actions. Keep recipients current and avoid routing sensitive diagnostic data unnecessarily.

## Example alert set

| Signal | Example condition | Suggested severity | Response |
| --- | --- | --- | --- |
| VM availability | Availability signal indicates an outage | Sev 1 or 2 | Check VM health, boot diagnostics, and recent changes |
| CPU utilization | Sustained high utilization over an evaluation window | Sev 2 or 3 | Inspect workload demand and process-level telemetry |
| OS disk free space | Free space below an environment-specific threshold | Sev 2 or 3 | Identify growth source and plan safe capacity remediation |
| Heartbeat | Expected VM heartbeat is missing | Sev 2 | Check agent health, VM state, and network path |
| Failed deployments or changes | Selected Activity Log operation fails | Sev 2 or 3 | Review operation details and deployment history |

Thresholds should reflect workload baselines and service objectives. Use evaluation windows and alert dimensions to reduce transient noise. Define alert scope, severity, owner, and an actionable runbook for each production rule.

## Example KQL query

This query can be used as a starting point for a Log Analytics log search alert, when the `Heartbeat` table is being collected:

```kusto
Heartbeat
| summarize LastHeartbeat = max(TimeGenerated) by Computer
| where LastHeartbeat < ago(10m)
```

Adjust the time window to match collection frequency and operational needs. Validate the query against the tables and schema in your workspace before creating an alert rule.

## Alert response lifecycle

![Azure alert response lifecycle](images/azure-alert-lifecycle.svg)

1. **Collect:** Gather platform metrics, guest telemetry, and relevant Activity Log events.
2. **Evaluate:** Apply alert rules with clear scope, severity, and evaluation windows.
3. **Notify:** Route fired alerts through an Action Group to the right team or automation.
4. **Investigate:** Use dashboards, resource health, and Log Analytics to find cause and restore service.
5. **Improve:** Record the cause, tune noisy rules, and confirm the signal reflects service impact.

## Implementation checklist

- Create or select a Log Analytics workspace and confirm access and retention requirements.
- Deploy Azure Monitor Agent and associate Data Collection Rules for required guest telemetry.
- Configure alert rules for resource availability, workload health, capacity, and important control-plane events.
- Create Action Groups for the relevant responder teams and test notification delivery.
- Build a dashboard or workbook for service health and common investigation queries.
- Attach a runbook and owner to each actionable alert; periodically review noise and coverage.
- Protect exported logs and screenshots; remove tenant, subscription, host, IP, and user identifiers before publishing.

## Repository assets

- [Architecture image](images/azure-monitoring-architecture.svg)
- [Alert lifecycle image](images/azure-alert-lifecycle.svg)

