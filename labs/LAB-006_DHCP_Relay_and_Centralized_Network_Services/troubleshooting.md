# LAB-006 — Troubleshooting

| ID | Finding | Diagnosis and remediation | Disposition |
|---|---|---|---|
| DHCP-001 | Local IT_POOL on core | Architecture required a dedicated server; removed core pool and created IT/HR pools on SRV-INFRA | Resolved |
| DHCP-002 | IOS syntax and mode errors | Entered global configuration mode; used space-separated exclusion endpoints, pool mode and dotted subnet mask rather than wildcard or slash notation | Resolved |
| DHCP-003 | Excluded count reported 1 despite intended 49-address range | Running configuration confirmed range; counter semantics/root cause not established | Documented |
| DHCP-004 | Both clients failed DHCP before relay | Expected negative test; configured helper on both client SVIs and verified successful leases | Resolved |
| DHCP-005 | Residual exclusion after pool removal | Unsupported show command prompted running-config inspection; removed range in global configuration mode and verified no matching lines | Resolved |
| DHCP-006 | Default serverPool | Learner research indicated a built-in simulator pool; left unused. No adverse effect observed in tested client VLANs | Accepted simulator artifact; version-specific restrictions unverified |

## Lessons
Distinguish local DHCP service from relay architecture. Global service dhcp supports relay and need only be enabled once. Removing a pool does not necessarily remove global exclusions. Verify actual interface configuration and endpoint behavior rather than relying on a single counter. DHCP DORA uses four messages, not TCP's three-way handshake.

The learner independently researched relay syntax, corrected the architecture, inspected simulation events and removed residual configuration. No claim is made that all simulator behavior generalizes to physical IOS.
