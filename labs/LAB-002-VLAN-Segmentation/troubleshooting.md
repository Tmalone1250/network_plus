# LAB-002 — Troubleshooting Case Study

## Incident 1 — Trunk permitted VLANs but no active VLANs

**Observed:** CORE-SW's `show interfaces trunk` initially showed a functioning 802.1Q trunk, native VLAN 99 and an allowed VLAN list of 10,20,99, but `none` for allowed-and-active VLANs.

**Diagnostic command:** `show vlan brief` on CORE-SW.

**Evidence:** Only VLAN 1 and reserved VLANs 1002–1005 appeared in the output. VLANs 10, 20 and 99 were absent.

**Root cause:** The VLANs had not been created in the CORE-SW VLAN database. An allowed VLAN list on a trunk is *not* a VLAN creation operation.

**Remediation:** Create VLANs 10, 20 and 99 in CORE-SW global configuration mode. The allowed-and-active section subsequently displayed 10,20,99.

**Lesson:** Distinguish `vlan 20` (L2 VLAN creation), `interface vlan 20` (SVI creation), and `switchport trunk allowed vlan 20` (trunk allowance).

## Incident 2 — Native VLAN mismatch

**Observed log:**

```text
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on
GigabitEthernet0/1 (99), with ACCESS-SW GigabitEthernet0/1 (1).
```

**Interpretation:** The local trunk advertised native VLAN 99 while the peer advertised native VLAN 1 at the time of the warning.

**Remediation:** Set `switchport trunk native vlan 99` on both Gi0/1 interfaces. Later outputs displayed native VLAN 99.

**Lesson:** Match the native VLAN at both ends of an 802.1Q trunk to avoid unintended handling of untagged frames. Prefer an unused, explicitly designated native VLAN as part of a deliberate switch-hardening design.

## Incident 3 — STP forwarding state initially empty

**Observed:** ACCESS-SW reported VLANs 10,20,99 as allowed and active but initially `none` as spanning-tree forwarding/not-pruned.

**Subsequent observation:** The later command output listed 10,20,99 in the forwarding/not-pruned section.

**Likely explanation:** The output was captured during convergence or before all prerequisites were satisfied. There is insufficient `show spanning-tree` state history to prove the exact cause.

**Lesson:** Separate trunk *administrative configuration* from VLAN *active state* and VLAN *forwarding state*. Verify each rather than treating a trunking status as end-to-end proof.

## Incident 4 — Initial cross-VLAN ping failures after routing

**Observed:** After connected routes for VLAN 10 and 20 appeared, both first cross-VLAN ping series returned 0/4 replies. Repeated ping series succeeded (3/4 and 4/4 respectively).

**Interpretation:** Communication eventually succeeded in both directions, and the reply TTL was 127 rather than the intra-VLAN 128. Address resolution may explain transient failure, but there are no contemporaneous ARP records or simulation capture to confirm this.

**Lesson:** Repeat tests and inspect ARP/MAC tables or Packet Tracer Simulation Mode before assigning a root cause to transient packet loss.

## Next security extension

This routing lab proves reachability, **not security policy enforcement**. The follow-up lab should apply ACLs to distinguish permitted IT-to-HR services from denied traffic, with explicit allow/deny validation.
