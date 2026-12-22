# Routing remediation checkpoint — 2026-12-21

**v0.2.0 in progress.** Source: operator-provided Packet Tracer CLI output and reported pings; no independent simulator execution or new binary inspection.

## Verified changes

| Link | Core interface/IP | MainHQ interface/IP | Network | OSPF |
|---|---|---|---|---|
| Primary | SW-Campus1 Gi1/0/1 10.0.1.1/30 | Gi1/0/1 10.0.1.2/30 | 10.0.1.0/30 | FULL |
| Secondary | SW-Campus2 Gi1/0/1 10.0.1.5/30 | Gi1/0/7 10.0.1.6/30 | 10.0.1.4/30 | FULL |

All shown transit interfaces use 255.255.255.252, area 0, cost 1. MainHQ and Campus1 use OSPF process 1; Campus2 uses process 2. Process IDs are locally significant. Observed router IDs: Campus1 10.1.1.1, Campus2 10.2.2.2, MainHQ 192.168.50.1 (dedicated loopback/RID planned).

## Evidence excerpts

MainHQ neighbor table:
```text
10.1.1.1  1  FULL/DR   10.0.1.1  GigabitEthernet1/0/1
10.2.2.2  1  FULL/BDR  10.0.1.5  GigabitEthernet1/0/7
```
Campus2 learned 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.40.0/24 and 192.168.50.0/24 via 10.0.1.6, each [110/2]. Campus1 previously learned the same five via 10.0.1.2 [110/2]. MainHQ learned Campus1 loopback 10.1.1.1/32 and transit networks 10.0.2.0/30 and 10.0.3.0/30. After adding the second uplink, MainHQ showed equal-cost next hops 10.0.1.1 and 10.0.1.5 for the latter two networks. Campus2's cost to all five departmental prefixes fell from 3 (indirect) to 2 (direct).

Operator reported bidirectional primary-link pings and successful DEV-PC ping to Campus1 loopback 10.1.1.1. Secondary adjacency and route installation verified; independent end-to-end secondary-path and failover tests pending. Simulator interface summary reported 0/0 neighbors despite FULL neighbor table, syslog and installed routes; record as display inconsistency, not a verified absence of adjacency.

## Troubleshooting

- Original MainHQ Gi1/0/1 10.0.1.5/30 did not match Campus1 10.0.1.1/30 or the original MainHQ OSPF network statement. Readdressed MainHQ to 10.0.1.2/30 and retained network 10.0.1.0 0.0.0.3 area 0.
- Temporary /24 mask on MainHQ allowed direct ping but prevented broadcast Ethernet OSPF adjacency; corrected to /30.
- Secondary link previously unconfigured at MainHQ. Converted to routed port; corrected Campus2 temporary /24 mask and unintended OSPF process 1 participation; final interface summary shows process 2 on all Campus2 routed ports. Added network 10.0.1.4 0.0.0.3 area 0 to both intended processes; removed obsolete 10.0.1.0 statement from Campus2.
- Renamed Tech Annex distribution switch SW-Tech. Initial core neighbor IDs repeated across Admin and Tech paths; inspection showed both building switches had default Layer 2 ports and no OSPF/IP routing. This is consistent with core-to-core OSPF over unintended VLAN 1 bridging, not evidence of duplicate router IDs on the building switches.

## Next session (not implemented)

Convert Admin and Tech Annex uplinks to independent routed /30 segments. Preserve Campus1 Gi1/0/2 10.0.2.1/30 and Gi1/0/3 10.0.3.1/30. Proposed: Admin Gi1/0/2 10.0.2.2, Gi1/0/3 10.0.2.6; Campus2 Gi1/0/2 10.0.2.5; Tech Gi1/0/4 10.0.3.2, Gi1/0/3 10.0.3.6; Campus2 Gi1/0/3 10.0.3.5 (all /30). Proposed Admin RID/loopback 10.4.4.4/32/process 4, Tech 10.5.5.5/32/process 5, MainHQ 10.3.3.3/32, Campus2 loopback 10.2.2.2/32. Remove unintended transit bridging, verify adjacencies, then test failover. Passive departmental SVIs, DNS remediation, trunk restriction, STP/root placement, unused-port hardening and ACLs remain pending. Wireless design: Development wireless; Security, Executive and HR wired; other departmental connectivity options pending. GNS3 migration and defensive AI are future research goals.

The public v0.1.0 Packet Tracer binary and topology images remain historical. The [v0.2.0 checkpoint binary](../packet-tracer/LAB-001_Alchemy_Guild_Campus_v0.2.0_Routing_Checkpoint.pkt) and [five running-config exports](../configurations/v0.2.0/) are now published; repository availability verified. Campus1 startup save evidenced; other startup persistence, binary contents and credential inspection not independently verified.
