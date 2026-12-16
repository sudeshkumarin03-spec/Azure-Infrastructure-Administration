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
