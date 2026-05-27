![Enterprise Lab]({7E06D996-52C1-4097-BF38-C4B69DD8EC44}.png)

# Multi-Site Enterprise Network Lab

This project is a phased build of a realistic enterprise network designed inside Cisco Modeling Labs (CML). The goal is to construct a production-style environment from scratch, moving from basic layer 2/3 connectivity to network automation.

## Topology Overview
* **Headquarters:** 3-tier architecture with Catalyst 8000V core routers and IOSvL2 switches.
* **Branch Office:** Single router site connected via point-to-point WAN link.
* **Automation Hub:** Ubuntu node running Ansible and Python for configuration management.

## Project Phases
1. **[Complete] Phase 1:** Topology design, IP addressing schema, and device baseline configurations.
2. **[Complete] Phase 2:** Layer 2 switching (VLANs, Trunking, Port-Channels) and Layer 3 routing. Implemented single-area OSPF for internal HQ transit and eBGP for the WAN link to the Branch site. Configured route redistribution to inject the Branch LAN into OSPF and provide a default route to the Branch.
3. **[Pending] Phase 3:** Core network services (NAT, DHCP, ACLs) and Internet Edge.
4. **[Pending] Phase 4:** Infrastructure automation using Ansible playbooks.