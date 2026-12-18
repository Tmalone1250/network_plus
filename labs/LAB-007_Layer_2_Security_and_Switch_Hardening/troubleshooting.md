# LAB-007 — Troubleshooting

| Issue | Diagnosis and correction | Evidence |
|---|---|---|
| Core uplinks initially down | Configured Gi0/1–2 did not correspond to the initially connected FastEthernet ports. Corrected cabling. | Trunks connected, CDP identified both access switches. |
| HR client on wrong VLAN | SW-HR Fa0/2 was connected in VLAN 1 while Fa0/1 was configured for VLAN 20. Moved endpoint to Fa0/1. | Fa0/1 connected in VLAN 20; gateway and cross-VLAN pings passed. |
| Inter-VLAN routing unavailable before enabling routing | Core had configured SVIs but no ip routing. Enabled routing. | Both connected subnets appeared in the routing table. |
| Access/trunk configuration inconsistency | SW-IT Fa0/2 lacked explicit access mode and DTP disable; uplink had PortFast and lacked nonegotiate; HR uplink allowed VLAN 999. Corrected port modes, negotiation and allowlists, removed PortFast from trunk. | Running-config and trunk outputs confirmed intended design. |
| Native VLAN mismatch during initial setup | CDP and STP PVID inconsistent messages indicated peer mismatch. Set matching native VLAN 99. | Consistency restored in logs; trunks forwarded expected VLANs. |
| Port-security test did not trigger initially | Test was first connected to Fa0/2 while only Fa0/1 was secured. Moved to intended test interface. | Fa0/1 secure-shutdown and explicit psecure-violation log; recovered after removing test endpoint and bouncing port. |
| Unused SW-HR Fa0/2 initially missed | Status and VLAN outputs revealed VLAN 1 and notconnect. Applied parking-lot and shutdown configuration. | Fa0/2 disabled in VLAN 999. |
| BPDU Guard test prepared on wrong device first | Temporary settings initially entered on SW-ROUGE. Corrected to SW-IT Fa0/3, isolated VLAN 999, removed port security for test. | BPDU Guard explicit err-disable on SW-IT Fa0/3. |
| Temporary BPDU configuration remained after recovery | Inspected running config; restored original parking-lot profile, removed temporary PortFast/BPDU Guard, retained shutdown and port security. | Final Fa0/3 config matches baseline, learner reported all pings passed. |

## Lessons

Verify physical port mapping before changing logical configuration. Compare both trunk ends and distinguish link status from administrative mode. Verify a security control with a healthy baseline, a controlled negative test, the specific log/counter evidence, and a recovery test. A parking-lot VLAN is not a honeypot; MAC-based port security is not strong device authentication. Preserve actual simulator anomalies rather than replacing them with textbook outcomes.
