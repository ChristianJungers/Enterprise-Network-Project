# IP Addressing Schema

The network uses the private `10.0.0.0/8` block, segmented by site and function.

| Site | Purpose | VLAN | Subnet |
| :--- | :--- | :--- | :--- |
| **HQ** | Management | 99 | 10.1.99.0/24 |
| **HQ** | Users | 10 | 10.1.10.0/24 |
| **HQ** | Servers | 20 | 10.1.20.0/24 |
| **Branch** | Users | 10 | 10.2.10.0/24 |