# LAB-004 — Verification evidence

December 9, 2026. Operator-provided CLI excerpts and functional test confirmations.

## Infrastructure
CDP: SW-IT, SW-HR and SW-SRV on core Fa0/1, Fa0/2 and Fa0/3 respectively, each remote Fa0/1. All core trunks operational at 100 Mbps full duplex, native VLAN 99; allowed, active and forwarding VLANs respectively 10,99; 20,99; 30,99. Access switch status showed Fa0/1 trunk and Fa0/2 connected before access VLAN assignment.

Core SVIs Vlan10, Vlan20 and Vlan30 were up/up with addresses 192.168.10.1, 192.168.20.1 and 192.168.30.1. Routing output:

```text
Gateway of last resort is not set
C    192.168.10.0/24 is directly connected, Vlan10
C    192.168.20.0/24 is directly connected, Vlan20
C    192.168.30.0/24 is directly connected, Vlan30
```

## Baseline (11/11)
| Test | Observed |
|---|---|
| IT to own gateway | Pass |
| IT to HR ICMP | Pass |
| IT to SRV ICMP | Pass |
| HR to own gateway | Pass |
| HR to IT ICMP | Pass |
| HR to SRV ICMP | Pass |
| SRV to own gateway | Pass |
| SRV to IT ICMP | Pass |
| SRV to HR ICMP | Pass |
| IT to SRV HTTP | Pass |
| HR to SRV HTTP | Pass |

## Post-ACL (9/9)
| Test | Expected | Operator reported |
|---|---|---|
| HR to IT ICMP | Fail | Fail |
| HR to SRV ICMP | Fail | Fail |
| HR to own gateway ICMP | Pass | Pass |
| HR to SRV HTTP | Pass | Pass |
| IT to SRV ICMP | Pass | Pass |
| IT to SRV HTTP | Pass | Pass |
| IT to HR ICMP | Fail | Timeout |
| SRV to IT ICMP | Pass | Pass |
| SRV to HR ICMP | Fail | Timeout |

These are test outcomes, not packet-delivery statistics. Other protocols and the final catch-all deny were not independently exercised.

## ACL 100 counters
| Sequence | Rule | Initial | Latest |
|---|---|---:|---:|
| 10 | Permit TCP to server port 80 | 5 | 5 |
| 20 | Deny ICMP to server subnet | 4 | 8 |
| 30 | Deny IP to IT subnet | 4 | 8 |
| 40 | Permit ICMP to HR gateway | 4 | 4 |
| 50 | Deny IP any any | No count displayed | No count displayed |

Latest displayed total: 25 matches, 9 permit and 16 deny. Named HR_FILTER showed no match counts.

## Persistence and limitations
Startup-config (2578 bytes, simulated IOS 12.2(37)SE1) contains both ACL definitions and all three SVIs, but no ip access-group binding. Operator reported completion of save/reopen instructions; individual post-reopen results were not separately supplied. Device reboot persistence is unverified. Peer-side trunk allowed lists and final access-port CLI output were not separately captured. Functional tests support the intended forwarding behavior.
