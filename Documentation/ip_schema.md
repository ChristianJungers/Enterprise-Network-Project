# IP Addressing Schema

The network uses the private `10.0.0.0/8` block, segmented by site and function.

| Site | Purpose | VLAN | Subnet |
| :--- | :--- | :--- | :--- |
| **HQ** | Management | 99 | 10.1.99.0/24 |
| **HQ** | Users | 10 | 10.1.10.0/24 |
| **HQ** | Servers | 20 | 10.1.20.0/24 |
| **Branch** | Users | 10 | 10.2.10.0/24 |

### Point-to-Point Transit Links

All internal transit routing uses `/30` subnets carved from the `10.1.255.0/24` block.

| Transit Path | Subnet | Device 1 IP | Device 2 IP |
| :--- | :--- | :--- | :--- |
| **HQ-Core1 to HQ-DSW1** | 10.1.255.0/30 | 10.1.255.1 | 10.1.255.2 |
| **HQ-Core2 to HQ-DSW2** | 10.1.255.4/30 | 10.1.255.5 | 10.1.255.6 |
| **HQ-DSW1 to HQ-DSW2 (Port-Channel)** | 10.1.255.16/30 | 10.1.255.17 | 10.1.255.18 |

### WAN Architecture

The WAN link simulates a dedicated circuit using eBGP for route exchange.

| Site Connection | Subnet | HQ IP | Branch IP |
| :--- | :--- | :--- | :--- |
| **HQ Core 1 to Branch Router** | 172.16.0.0/30 | 172.16.0.1 | 172.16.0.2 |