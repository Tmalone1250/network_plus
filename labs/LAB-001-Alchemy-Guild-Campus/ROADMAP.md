# Proposed roadmap — The Mission

| Version | Objective | Acceptance criteria |
|---|---|---|
|0.1.0|Historical baseline|Document observed behavior and limitations; sanitize public artifact.|
|0.2.0|Main HQ remediation|In progress: dual routed uplinks and OSPF verified; resolve DNS target and repeat remaining baseline tests.|
|0.3.0|Admin and Tech Annex routed backbone|Checkpoint verified: six routed links, five loopbacks, ECMP and controlled Tech uplink failover. Department VLANs and endpoint tests remain pending.|
|0.4.0|Campus OSPF and access networks|Backbone adjacencies and learned routes observed; complete departmental VLANs and cross-building endpoint tests; clean stale OSPF statement and standardize router IDs/passive interfaces.|
|0.5.0|DHCP/DNS services|Verify leases, resolver settings and name resolution.|
|0.6.0|Redundancy|Initial single-link failure demonstrated at v0.3.0; measure convergence, verify restored ECMP and test additional failure scenarios.|
|0.7.0|Security hardening|Test allowed/denied flows and management protections.|
|0.8.0|Monitoring|Validate supported telemetry and alerting.|
|0.9.0|Defensive AI research|Evaluate isolated external lab telemetry and detection with human oversight.|
|1.0.0|Validated simulation|Document acceptance tests and remaining limitations.|

Future milestones are proposals, not completed work. Enterprise wireless is a proposed additional workstream: Development wireless, Security/Executive/HR wired; other departmental connectivity pending. Future GNS3 logical reconstruction for isolated defensive AI research is planned, not performed. External lab tooling may be necessary for telemetry and AI.
