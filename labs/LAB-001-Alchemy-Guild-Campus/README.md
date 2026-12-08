# LAB-001 — Alchemy Guild Corporate Campus Network

**The Mission | v0.1.0 | In development**

A fictional Cisco Packet Tracer enterprise campus, originally built before formal Network+ coursework. Main HQ is partially implemented; Admin Building and Tech Annex remain unfinished. This is not an employer's network.

## Architecture
Two campus core switches (3650 per CDP) connect to Main HQ's multilayer switch. Five departmental 2960 switches connect via 802.1Q trunks. Main HQ uses five /24 SVIs and Layer 3 routing. One routed campus uplink is configured; the second remains an access port.

## Verified baseline
Five addressed SVIs up/up; five active trunks; five gateway reachability tests passed from Development; DNS server reachable and name resolution successful; Security PC reached Development PC and server. DNS destination .205 did not respond. OSPF has no neighbors or learned routes.

See [inventory and evidence](evidence/baseline-verification.md), [audit](audits/baseline-technical-audit.md), [roadmap](ROADMAP.md), [security](SECURITY.md) and [changelog](CHANGELOG.md).

## Public artifacts

[Download sanitized Packet Tracer project](packet-tracer/LAB-001_Campus_v0.1.0_Public.pkt)

### Logical topology
![Logical campus topology](evidence/alchemy_guild_campus.png)

### Physical topology
![Physical campus topology](evidence/alchemy_guild_campus_physical.png)

The diagrams depict the intended campus, not proof that all links or buildings are operational.

 No claim of campus-wide connectivity, failover or security enforcement is made.
