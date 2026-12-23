# Network+ Engineering Labs

Hands-on network engineering and security labs built while preparing for the **CompTIA Network+ N10-009** certification.

These are **Cisco Packet Tracer simulations**, not production deployments. Each lab emphasizes architecture, configuration, verification, and troubleshooting evidence so another learner or recruiter can understand and reproduce the work.

## Engineering labs

| Lab | Focus | Platform | Status |
| --- | --- | --- | --- |
| [LAB-001 — Alchemy Guild Corporate Campus Network](labs/LAB-001-Alchemy-Guild-Campus/README.md) | Enterprise campus, VLANs, SVIs, OSPF, DNS, baseline audit | Cisco Packet Tracer | In development; campus OSPF backbone and controlled link failover verified |
| [LAB-002 — VLAN Segmentation & Inter-VLAN Routing](labs/LAB-002-VLAN-Segmentation/README.md) | VLAN 10/20, IEEE 802.1Q trunking, native VLAN 99, SVIs, Layer 3 routing, troubleshooting | Cisco Packet Tracer | Completed; tested |
| [LAB-003 — OSPF Fundamentals](labs/LAB-003-OSPF-Fundamentals/README.md) | Single-area OSPF, /30 transit, passive interfaces, DR/BDR, dynamic routes | Cisco Packet Tracer | Completed; artifacts published |
| [LAB-004 — Extended ACLs & Network Access Control](labs/LAB-004-Extended-ACLs/README.md) | Restricted trunks, extended IPv4 ACLs, protocol filtering, troubleshooting | Cisco Packet Tracer | Functionally validated; artifacts published |
| [LAB-005 — Wireless Networking & Security](labs/LAB-005-Wireless-Networking/README.md) | WPA2/AES, wireless VLANs, DHCP, extended ACLs | Cisco Packet Tracer | Functionally validated; artifacts published |
| [LAB-006 — DHCP Relay & Centralized Network Services](labs/LAB-006_DHCP_Relay_and_Centralized_Network_Services/README.md) | Centralized DHCP/DNS, relay, negative testing, IOS troubleshooting | Cisco Packet Tracer | Functionally validated; artifacts published |
| [LAB-007 — Layer 2 Security & Switch Hardening](labs/LAB-007_Layer_2_Security_and_Switch_Hardening/README.md) | Port security, DTP, parking-lot VLAN, BPDU Guard, troubleshooting | Cisco Packet Tracer | Functionally validated; artifacts included; independent assessment pending |

## Evidence-driven lab format

Every lab documents:
1. **Objective and topology** — devices, networks, cabling, and design rationale.
2. **Implementation** — commands, settings, and any prerequisites.
3. **Verification** — expected vs. observed behavior and supporting command output.
4. **Troubleshooting** — actual faults, diagnosis, remediation, and lessons learned.
5. **Artifacts** — the Packet Tracer project, screenshots, and configurations when uploaded.

## About the projects

LAB-002 validates communication **within** each department while VLAN segmentation is in place, then enables inter-VLAN communication through switched virtual interfaces (SVIs) on a Cisco 3560 multilayer switch. The exercise includes diagnosing absent VLAN database entries and a native-VLAN mismatch.

See [LAB-002's case study](labs/LAB-002-VLAN-Segmentation/README.md) for the topology and verified outcomes.

## Planned learning areas

Link aggregation and spanning tree, advanced access control, advanced dynamic routing and convergence, and network telemetry/monitoring. Planned labs will not be marked complete until implemented and validated.

## Portfolio

[trevormalone.dev](https://trevormalone.dev)

---
*All IP addresses shown are private RFC 1918 lab addresses. Packet Tracer models and interface behavior may differ from physical Cisco hardware.*
