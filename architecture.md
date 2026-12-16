# Azure Infrastructure Architecture

This reference diagram shows how core Azure infrastructure services fit together in a typical environment. Adapt the boundaries, regions, and services to match the environment you administer.

```mermaid
flowchart TB
    subgraph ID[Identity and governance]
        Entra[Microsoft Entra ID]
        RBAC[Azure RBAC]
        Policy[Azure Policy]
        Entra --> RBAC
        Policy -. governance .-> RBAC
    end

    subgraph AZ[Azure subscription]
        subgraph VNET[Virtual Network]
            NSG[Network Security Groups]
            subgraph SUBNETS[Workload subnets]
                VM1[Windows VM]
                VM2[Linux VM]
            end
            NSG -. filters traffic .-> SUBNETS
        end

        Storage[Storage Account]
        subgraph OPS[Operations and protection]
            Monitor[Azure Monitor]
            Logs[Log Analytics workspace]
            Backup[Azure Backup]
            Vault[Recovery Services vault]
            ASR[Azure Site Recovery]
            Defender[Defender for Cloud]
        end
    end

    Users[Administrators and workload users] --> Entra
    RBAC --> VNET
    RBAC --> Storage
    VM1 --> Storage
    VM2 --> Storage
    VM1 --> Monitor
    VM2 --> Monitor
    Storage --> Monitor
    Monitor --> Logs
    VM1 --> Backup
    VM2 --> Backup
    Backup --> Vault
    VM1 -. replication .-> ASR
    VM2 -. replication .-> ASR
    VNET --> Defender
    VM1 --> Defender
    VM2 --> Defender
    Storage --> Defender
```

## Diagram notes

- **Identity and governance:** Microsoft Entra ID provides identities; Azure RBAC controls resource access, while Azure Policy applies governance requirements.
- **Network and compute:** Windows and Linux virtual machines run in workload subnets inside a VNet. NSGs filter network traffic.
- **Data:** Workloads connect to a Storage Account using the access configuration appropriate to the environment.
- **Operations:** Azure Monitor collects metrics and alerts, with log data queried in Log Analytics. Defender for Cloud provides security posture and workload protection capabilities.
- **Resilience:** Azure Backup protects workloads through a Recovery Services vault. Azure Site Recovery supports replication and recovery to a configured secondary location.

> This is a conceptual reference architecture. Exact network paths, private endpoints, firewalls, regions, vault configuration, and identity design depend on the workload and environment.
