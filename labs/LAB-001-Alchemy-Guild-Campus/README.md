# LAB-001 — Alchemy Guild Corporate Campus Network

**The Mission | v0.2.0 (routing checkpoint) | In development**

A fictional Cisco Packet Tracer enterprise campus, originally built before formal Network+ coursework. Main HQ is partially implemented; Admin Building and Tech Annex remain unfinished. This is not an employer's network.

## Architecture
Two campus core switches (3650 per CDP) connect to Main HQ's multilayer switch. Five departmental 2960 switches connect via 802.1Q trunks. Main HQ uses five /24 SVIs and Layer 3 routing. Both Main HQ campus uplinks are now routed /30 links with FULL OSPF adjacencies in area 0. Admin and Tech Annex still require routed uplink remediation.

## Historical baseline (v0.1.0)
Five addressed SVIs up/up; five active trunks; five gateway reachability tests passed from Development; DNS server reachable and name resolution successful; Security PC reached Development PC and server. DNS destination .205 did not respond. OSPF has no neighbors or learned routes.

## Current checkpoint — 2026-12-21
- Primary and secondary MainHQ routed uplinks operational; both FULL OSPF adjacencies verified.
- All five MainHQ department prefixes learned on each core; Campus2 now prefers the direct path (OSPF cost 2 versus 3).
- DEV-PC reached Campus1's loopback (operator-reported).
- Admin and Tech Annex remain Layer 2 transit paths pending remediation; no campus-wide failover or security validation yet.

See [routing checkpoint evidence](evidence/routing-remediation-2026-12-21.md) and [inventory and evidence](evidence/baseline-verification.md), [audit](audits/baseline-technical-audit.md), [roadmap](ROADMAP.md), [security](SECURITY.md) and [changelog](CHANGELOG.md).

## Public artifacts

[Download v0.2.0 routing checkpoint Packet Tracer project](packet-tracer/LAB-001_Alchemy_Guild_Campus_v0.2.0_Routing_Checkpoint.pkt) — operator-uploaded binary, repository availability verified; no independent simulator execution or credential inspection.

[Download historical v0.1.0 sanitized Packet Tracer project](packet-tracer/LAB-001_Campus_v0.1.0_Public.pkt)

### v0.2.0 routing checkpoint switch exports

[Five multilayer switch running configurations](configurations/v0.2.0/): MainHQ, Campus1, Campus2, Admin and Tech. Operator-provided CLI exports reviewed for visible credentials; none observed. Admin and Tech configurations reflect unfinished building routing. Campus1 export includes a successful `copy run start`; startup persistence on the remaining devices is not evidenced by these running-config exports.

### Logical topology
![Logical campus topology](evidence/alchemy_guild_campus.png)

### Physical topology
![Physical campus topology](evidence/alchemy_guild_campus_physical.png)

The topology diagrams and original v0.1.0 binary remain historical artifacts. The v0.2.0 binary is available above. The diagrams depict the intended campus, not proof that all links or buildings are operational.

 No claim of campus-wide connectivity, failover or security enforcement is made.
