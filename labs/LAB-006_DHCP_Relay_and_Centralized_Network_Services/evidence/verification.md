# LAB-006 — Verification evidence

## CLI evidence
CDP confirmed core Fa0/1 → SW-IT Fa0/1, Fa0/2 → SW-HR Fa0/1, Fa0/3 → SW-SRV Fa0/1. All three links negotiated 100 Mbps full duplex. Trunk output on both ends confirmed 802.1Q, native VLAN 99 and respective allowed/active/forwarding VLANs 10,99; 20,99; 30,99. Access switch VLAN output confirmed Fa0/2 assignments.

Core SVI output:
```text
Vlan1   unassigned    administratively down down
Vlan10  192.168.10.1  up up
Vlan20  192.168.20.1  up up
Vlan30  192.168.30.1  up up
```
Routing table: three directly connected /24 networks; no gateway of last resort. show ip interface vlan10 and vlan20 each displayed Helper address is 192.168.30.250.

After cleanup, show ip dhcp pool returned no pools; show running-conf | include excluded-address returned no matching lines.

## Functional outcomes
| Test | Expected | Observed | Evidence |
|---|---|---|---|
| Server to three gateways | Reachable | All successful | Learner report |
| IT DHCP before relay | Fail | Failed | Learner report |
| HR DHCP before relay | Fail | Failed | Learner report |
| IT DHCP after relay | Correct lease | 192.168.10.50/24, gateway .10.1, DNS 192.168.30.250 | Client screenshot |
| HR DHCP after relay | Correct lease | 192.168.20.50/24, gateway .20.1, DNS 192.168.30.250 | Client screenshot |
| Both clients to gateways/server and each other | Reachable | Passed | Learner report |
| DNS service and A record | Configured | Passed | Learner report/checklist |
| Resolve and ping infra.ag.lan from both clients | Successful | Passed | Learner report/checklist |
| Save all switches, reopen project, renew leases and repeat connectivity/DNS checks | Successful | Passed | Learner checklist |

Simulation event screenshots showed client/core/server paths in both directions. Protocol columns and DHCP fields were not visible; no packet-level giaddr claim or performance benchmark is made. Screenshots of client leases and simulation events were reviewed during the lab but are not uploaded here. [Published topology](../topology.png).

No independent simulator execution, device reboot test or full final running/startup configuration comparison was performed.
