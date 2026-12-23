# Campus routed backbone checkpoint — 2026-12-22

**v0.3.0 — in development.** Evidence: operator-provided CLI outputs, five final running-config exports, and repository metadata. No independent Packet Tracer execution.

## Transit addressing and OSPF

All links are routed ports (`no switchport`), /30 (255.255.255.252), area 0, wildcard 0.0.0.3. The core and leaf ends have independent point-to-point Ethernet segments; OSPF uses the observed broadcast network type with DR/BDR elections.

| Link | Subnet | Core interface / IP | Leaf interface / IP |
|---|---|---|---|
| Campus1–MainHQ | 10.0.1.0/30 | Gi1/0/1 · 10.0.1.1 | Gi1/0/1 · 10.0.1.2 |
| Campus2–MainHQ | 10.0.1.4/30 | Gi1/0/1 · 10.0.1.5 | Gi1/0/7 · 10.0.1.6 |
| Campus1–Admin | 10.0.2.0/30 | Gi1/0/2 · 10.0.2.1 | Gi1/0/2 · 10.0.2.2 |
| Campus2–Admin | 10.0.2.4/30 | Gi1/0/2 · 10.0.2.5 | Gi1/0/3 · 10.0.2.6 |
| Campus1–Tech | 10.0.3.0/30 | Gi1/0/3 · 10.0.3.1 | Gi1/0/4 · 10.0.3.2 |
| Campus2–Tech | 10.0.3.4/30 | Gi1/0/3 · 10.0.3.5 | Gi1/0/3 · 10.0.3.6 |

| Switch | OSPF process | Loopback0 (/32) | Observed router ID |
|---|---:|---|---|
| SW-Campus1 | 1 | 10.1.1.1 | 10.1.1.1 |
| SW-Campus2 | 2 | 10.2.2.2 | 10.2.2.2 |
| SW-Admin | 3 | 10.3.3.3 | 10.3.3.3 (automatic selection in export) |
| SW-Tech | 4 | 10.4.4.4 | 10.4.4.4 |
| SW-MainHQ | 1 | 10.5.5.5 | 10.5.5.5 |

Local OSPF process IDs need not match between neighbors. Each loopback is advertised using an exact-match wildcard (0.0.0.0). A router ID alone does not create an interface or advertise a reachable address.

## Verification

- Six unique core-to-leaf FULL adjacencies observed during the session; Campus1's final neighbor table lists MainHQ, Admin and Tech separately. MainHQ's new router ID 10.5.5.5 is visible on Campus1.
- All five HQ departmental prefixes (192.168.10.0/24 through 192.168.50.0/24 in increments of 10) propagate to Admin and Tech. Both leaves installed two equal-cost routes to HQ at [110/3] with both uplinks active.
- Admin learned all four remote loopbacks. Ping to Tech loopback 10.4.4.4, HQ loopback 10.5.5.5 and Development gateway 192.168.40.1 each succeeded 5/5 in the supplied output.
- Tech direct transit pings to 10.0.3.1 and 10.0.3.5 succeeded 5/5 before the controlled failure.

### Controlled Tech uplink failure and recovery

With Tech Gi1/0/4 down, the remaining adjacency was 10.2.2.2 FULL via 10.0.3.5 on Gi1/0/3. Example route entries:

```text
O 10.3.3.3/32 [110/3] via 10.0.3.5, GigabitEthernet1/0/3
O 192.168.40.0/24 [110/3] via 10.0.3.5, GigabitEthernet1/0/3
O 10.1.1.1/32 [110/4] via 10.0.3.5, GigabitEthernet1/0/3
```

Both Tech-to-Admin-loopback and Tech-to-Development-gateway pings succeeded 5/5 with the primary link down. Traceroute to 192.168.40.1 showed 10.0.3.5 (Campus2), then 10.0.1.6 (MainHQ). Restoring Gi1/0/4 generated a link-up event and an OSPF LOADING-to-FULL log for neighbor 10.1.1.1. The pasted final neighbor excerpt lists only Campus2; a complete post-recovery two-neighbor/ECMP snapshot was not captured there. The final config export has no shutdown on either routed port. Admin failover exercise was reported successful by the operator; full CLI evidence for that exercise is not supplied here.

This demonstrates alternate-path reachability after observed convergence, not zero packet loss during reconvergence, measured convergence time, a complete core outage, or endpoint-level campus-wide acceptance.

## Troubleshooting and remaining cleanup

- Replaced unintended Layer 2 bridging between the cores through Admin/Tech with independent Layer 3 transit interfaces and non-overlapping /30 networks.
- Corrected Campus2's Admin interface addressing after an initial failed ping; corrected OSPF matching for the actual Tech /30 network.
- Added the missing Tech loopback after discovering that a configured OSPF router ID and a network statement did not make 10.4.4.4 reachable. Added Campus2 and MainHQ loopbacks; MainHQ switched from an SVI-derived router ID to 10.5.5.5.
- Campus2 export still contains `network 10.0.2.0 0.0.0.3 area 0`, which matches no currently assigned local interface. It is inactive in this configuration; remove during cleanup. Admin's loopback-derived router ID is verified operational, but explicit configuration would make it deterministic.
- The simulator's OSPF interface brief sometimes shows 0/0 neighbors while neighbor tables and routing evidence show FULL; use the latter for validation.
- Admin and Tech departmental VLANs, endpoint tests, HQ DNS remediation, passive user-facing SVIs, trunk and STP hardening, DHCP, ACLs, wireless, telemetry and measured failover remain unfinished.

## Artifacts

[Final five running-config exports](../configurations/v0.3.0/) (reviewed for visible credentials; none observed). The operator reports saving the configurations and project; startup persistence is not proven by running-config snapshots alone.

[Packet Tracer v0.3.0](../packet-tracer/LAB-001_Alchemy_Guild_Campus_v0.3.0.pkt) is present on main (912,166 bytes; Git blob 823d618108a992da6b19f6f89651d1c8244e9610). Binary contents, credential sanitization and simulation execution have not been independently verified. The operator supplied a revised [physical campus view](alchemy_guild_campus_physical_v0.3.0.webp) after reorganizing devices into their buildings. The image shows Main HQ, Admin and Tech Annex connected in the simulator's physical layout; routing and redundancy are established by the CLI evidence, not the image alone. The historical logical and physical images are retained. The updated screenshot is not evidence that the current repository binary contains the later physical layout changes.
