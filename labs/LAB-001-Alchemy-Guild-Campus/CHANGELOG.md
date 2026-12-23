# Changelog

## v0.3.0 — 2026-12-22 (in development)
- Converted Admin and Tech Annex campus uplinks to separate routed /30 links; six unique FULL core-to-leaf adjacencies observed in area 0.
- Added/advertised /32 loopbacks across all five multilayer switches; aligned MainHQ router ID with its loopback.
- Verified Admin and Tech learned HQ department prefixes with two equal-cost next hops; confirmed remote loopback and gateway reachability.
- Controlled Tech primary-link outage retained reachability through Campus2; restoration produced a FULL adjacency log. Full post-restoration ECMP snapshot and convergence timing remain pending.
- Included five current running-config exports and linked the uploaded v0.3.0 Packet Tracer project. Historical artifacts retained.
- Added revised physical campus screenshot showing interbuilding cabling and operator-reported device placement cleanup; preserved historical topology imagery.
- Departmental access networks, DNS, wireless and security controls remain in development.

## v0.2.0 — 2026-12-21 (in progress)
- Corrected MainHQ primary /30 transit addressing and subnet mask; established Campus1 OSPF adjacency.
- Configured secondary /30 routed uplink and OSPF with Campus2; verified two FULL adjacencies and route propagation.
- Diagnosed unintended core-to-core connectivity through unconfigured building switches; renamed SW-Tech.
- Verified DEV-PC reachability to Campus1 loopback; failover, Admin/Tech remediation and DNS remain pending.
- Published routing evidence, five switch configuration exports, and the operator-uploaded v0.2.0 Packet Tracer routing checkpoint; historical v0.1.0 artifacts retained. Binary repository availability verified; no independent simulator or credential inspection.

## v0.1.0 — 2026-12-07
- Documented original Main HQ topology, addressing, trunking, SVIs, OSPF, PVST and DNS.
- Recorded nine passing functional checks and one failed destination reachability check.
- Recorded twelve audit findings.
- Removed personal enable secret from public copy; operator reviewed remaining devices and confirmed final checklist.
- No functional remediation. Other buildings remain unfinished.
- Public sanitized Packet Tracer binary and both topology images published; repository paths verified.
