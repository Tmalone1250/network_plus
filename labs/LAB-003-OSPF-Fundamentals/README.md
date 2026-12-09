# LAB-003 — OSPF Fundamentals

**Platform:** Cisco Packet Tracer | **Date:** December 8, 2026 | **Status:** Technical validation complete; project artifact pending upload.

## Objective
Configure single-area OSPF between two Cisco 2911 routers and demonstrate dynamic routing between separate LANs without static routes.

## Topology
PC1 — 2960 switch — Router1 — Router2 — 2960 switch — PC2.

| Device/interface | Address |
|---|---|
| PC1 | 192.168.10.10/24 |
| Router1 G0/0 | 192.168.10.1/24 |
| Router1 G0/1 | 10.0.0.1/30 |
| Router2 G0/1 | 10.0.0.2/30 |
| Router2 G0/0 | 192.168.20.1/24 |
| PC2 | 192.168.20.10/24 |

PC gateways are their respective router LAN addresses.

## Implementation
Configure the interfaces using the addresses above and enable them with `no shutdown`. Configure OSPF on Router1:

```text
router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/0
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
```

On Router2:

```text
router ospf 1
 router-id 2.2.2.2
 passive-interface GigabitEthernet0/0
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
```

Passive LAN interfaces advertise their networks without forming LAN neighbor adjacencies.

## Results
Both routers reached FULL adjacency, learned the remote LAN with administrative distance 110 and cost 2, and passed bidirectional ping and traceroute. Cross-LAN packet loss fell from 100% (0/8 received) before OSPF to 0% (8/8 received) afterward.

- [Verification evidence](evidence/verification.md)
- [Troubleshooting and observations](troubleshooting.md)

## Artifacts
Packet Tracer project and topology screenshot pending upload. Configuration persistence has not yet been confirmed. This is an educational simulation, not a production deployment. Evidence is based on operator-provided CLI output, not independent simulator execution.

## Related work
This lab provides a foundation for the planned OSPF remediation in [LAB-001](../LAB-001-Alchemy-Guild-Campus/README.md); it does not modify that campus network.
