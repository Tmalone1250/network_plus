# Changelog

## v0.2.0 — 2026-12-21 (in progress)
- Corrected MainHQ primary /30 transit addressing and subnet mask; established Campus1 OSPF adjacency.
- Configured secondary /30 routed uplink and OSPF with Campus2; verified two FULL adjacencies and route propagation.
- Diagnosed unintended core-to-core connectivity through unconfigured building switches; renamed SW-Tech.
- Verified DEV-PC reachability to Campus1 loopback; failover, Admin/Tech remediation and DNS remain pending.
- Published routing evidence only; historical v0.1.0 artifacts retained.

## v0.1.0 — 2026-12-07
- Documented original Main HQ topology, addressing, trunking, SVIs, OSPF, PVST and DNS.
- Recorded nine passing functional checks and one failed destination reachability check.
- Recorded twelve audit findings.
- Removed personal enable secret from public copy; operator reviewed remaining devices and confirmed final checklist.
- No functional remediation. Other buildings remain unfinished.
- Public sanitized Packet Tracer binary and both topology images published; repository paths verified.
