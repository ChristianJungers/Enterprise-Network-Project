# Multi-Site Enterprise Network Lab

This project is a phased build of a realistic enterprise network designed inside Cisco Modeling Labs (CML). The goal is to construct a production-style environment from scratch, moving from basic layer 2/3 connectivity to network automation.

## Topology Overview
* **Headquarters:** 3-tier architecture with Catalyst 8000V core routers and IOSvL2 switches.
* **Branch Office:** Single router site connected via point-to-point WAN link.
* **Automation Hub:** Ubuntu node running Ansible and Python for configuration management.

## Project Phases
1. **Phase 1:** Topology design, IP addressing schema, and device baseline configurations.
2. **Phase 2:** Layer 2 switching (VLANs, Trunking, STP) and Layer 3 routing (OSPF, BGP).
3. **Phase 3:** Core network services (NAT, DHCP, ACLs).
4. **Phase 4:** Infrastructure automation using Ansible playbooks.