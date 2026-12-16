# Azure VM inventory flow

```mermaid
flowchart LR
    Admin[Administrator] --> Auth[Sign in with Connect-AzAccount]
    Auth --> Script[Get-AzureVmInventory.ps1]
    Script --> Context[Select current or requested subscription]
    Context --> VMs[Read VM details and power state]
    Context --> NICs[Read NIC and IP configuration]
    VMs --> Join[Join VM, network, and tag data]
    NICs --> Join
    Join --> CSV[Export inventory CSV]
    Script -. read-only Azure queries .-> Azure[Azure Resource Manager]
    Azure --> VMs
    Azure --> NICs
```

The script reads VM, network interface, and public IP information from the selected subscription, then writes a CSV report locally. It does not create, modify, or delete Azure resources.
