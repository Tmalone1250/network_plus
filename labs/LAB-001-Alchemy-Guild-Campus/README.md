# LAB-001 — Alchemy Guild Corporate Campus Network

**The Mission | v0.3.0 (campus routed backbone checkpoint) | In development**

A fictional Cisco Packet Tracer enterprise campus, originally built before formal Network+ coursework. This is not an employer's network.

## Architecture

Two campus core switches (3650 per CDP) connect to three building multilayer switches: Main HQ, Administration and Tech Annex, each via two distinct routed /30 links in OSPF area 0. Main HQ uses five /24 SVIs and five departmental 2960 switches connected by 802.1Q trunks. All five multilayer switches have advertised /32 loopbacks. Admin and Tech departmental access networks remain unfinished.

## Historical baseline (v0.1.0)

Five addressed SVIs up/up; five active trunks; five gateway reachability tests passed from Development; DNS server reachable and name resolution successful; Security PC reached Development PC and server. DNS destination .205 did not respond. OSPF had no neighbors or learned routes.

## Current checkpoint — 2026-12-22

- Six independent routed /30 transit links; six unique FULL OSPF adjacencies observed during implementation.
- Five /32 loopbacks; MainHQ router ID changed to 10.5.5.5 and verified by Campus1.
- All five HQ /24 department prefixes learned by Admin and Tech; two equal-cost paths [110/3] through the cores verified.
- Controlled Tech uplink failure retained reachability to Admin's loopback and HQ's Development gateway (5/5 pings each); traceroute confirmed Campus2 path. Restoration generated a FULL adjacency log; a complete post-restoration ECMP snapshot was not supplied.
- Admin and Tech departmental VLANs, endpoint tests, DNS, security hardening and wireless remain in development.

See [campus routing and failover evidence](evidence/campus-ospf-2026-12-22.md), [previous routing checkpoint](evidence/routing-remediation-2026-12-21.md), [baseline](evidence/baseline-verification.md), [audit](audits/baseline-technical-audit.md), [roadmap](ROADMAP.md), [security](SECURITY.md) and [changelog](CHANGELOG.md).

## Public artifacts

[Download v0.3.0 Packet Tracer project](packet-tracer/LAB-001_Alchemy_Guild_Campus_v0.3.0.pkt) — operator-uploaded binary; repository availability verified, no independent simulator execution or binary credential inspection.

[Download historical v0.2.0 routing checkpoint](packet-tracer/LAB-001_Alchemy_Guild_Campus_v0.2.0_Routing_Checkpoint.pkt)

[Download historical v0.1.0 sanitized project](packet-tracer/LAB-001_Campus_v0.1.0_Public.pkt)

### Switch exports

[Five v0.3.0 multilayer switch running configurations](configurations/v0.3.0/) — operator-provided, reviewed for visible credentials; none observed. Startup persistence is operator-reported, not independently verified.
[Historical v0.2.0 exports](configurations/v0.2.0/).

### Logical topology
![Logical campus topology](evidence/alchemy_guild_campus.png)

### Physical topology
![Physical campus topology — v0.3.0](evidence/alchemy_guild_campus_physical_v0.3.0.webp)

Updated operator-provided Packet Tracer physical view (2026-12-22): Main HQ, Admin and Tech Annex are shown in their corresponding building locations, with interbuilding backbone cabling visible. The operator reports reorganizing devices into their respective buildings. This view illustrates physical placement, not the six individual logical routed links or their operational state.

[Historical v0.1.0 physical topology](evidence/alchemy_guild_campus_physical.png). The logical topology image remains historical. The verified checkpoint covers routed backbone operation and controlled link failover, not complete campus endpoint connectivity, security enforcement, measured convergence or production readiness.
