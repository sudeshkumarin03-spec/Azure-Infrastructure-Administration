# Network Troubleshooting Case Study: VM-to-VM Timeout

> **Illustrative scenario:** The names and symptoms below are fictional. Replace them with sanitized details from your own incident before using this as a portfolio case study.

## Summary

An application VM in a workload subnet could no longer connect to a database VM on TCP port 1433 after a network security rule change. The VMs were running and application DNS resolution returned the expected private address, but the TCP connection timed out.

## Environment and impact

- Source: `app-vm-01` in `snet-app`
- Destination: `db-vm-01` in `snet-data`
- Protocol/port: TCP 1433
- Impact: Application requests needing the database failed; unrelated workloads remained healthy.
- Change correlation: An NSG rule update shortly before the first reported failure.

## Investigation

1. Confirmed the exact source, destination IP, port, protocol, and failure window with the application owner.
2. Verified the database hostname resolved to the expected private IP and confirmed the destination VM was running.
3. Used Network Watcher **Connection troubleshoot** from the source VM to the destination and port to identify the failing hop/configuration.
4. Reviewed the NIC's effective security rules and subnet/NIC NSGs. Found a higher-priority deny rule matching the source subnet before the intended allow rule.
5. Checked effective routes for an unexpected next hop, then checked the guest firewall and database listener. The route was expected, the guest firewall permitted the port, and the database service was listening.
6. Compared the NSG configuration to the approved change and confirmed the deny rule had been added with a broader source range than intended.

## Root cause and resolution

A newly added NSG deny rule took precedence over the database-port allow rule for traffic from the application subnet. The rule scope did not match the approved network design.

After change approval, the rule was corrected to the intended source range and priority. The team reran the connectivity check and application health test, then monitored for recurrence. The least-privilege source and destination scope were retained.

## Validation and prevention

- Verify both Network Watcher connectivity and application-level transactions.
- Review effective security rules on the destination NIC and check subnet and NIC NSGs together.
- Review effective routes when traffic traverses peering, VPN/ExpressRoute, or a network virtual appliance.
- Keep a documented rule owner, purpose, source, destination, port, and expiration/review date.
- Alert on service health and maintain a short connectivity runbook for common dependency ports.

## Diagnostic path

```mermaid
flowchart TD
    Start[Timeout reported] --> Scope[Confirm source, destination, port, time]
    Scope --> DNS{DNS resolves correctly?}
    DNS -- No --> DnsFix[Investigate DNS zone, resolver, records]
    DNS -- Yes --> NW[Network Watcher connection troubleshoot]
    NW --> NSG{NSG rule blocks flow?}
    NSG -- Yes --> Rules[Review effective rules and priority]
    NSG -- No --> Route{Route or next hop unexpected?}
    Route -- Yes --> RouteFix[Review UDR, peering, NVA path]
    Route -- No --> Guest[Check guest firewall and listening service]
    Rules --> Change[Make approved least-privilege correction]
    RouteFix --> Change
    Guest --> Change
    DnsFix --> Validate[Retest connectivity and application]
    Change --> Validate
```

## References

- [Troubleshoot connectivity between Azure VMs](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-troubleshoot-connectivity-problem-between-vms)
- [Connection troubleshoot overview](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview)
- [Diagnose a VM network traffic filter problem](https://learn.microsoft.com/en-us/azure/virtual-network/diagnose-network-traffic-filter-problem)
