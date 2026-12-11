# LAB-005 — Wireless Networking & Security

The Mission | December 10, 2026 | Cisco Packet Tracer | Functionally validated

## Design
Cisco 3560-24PS SW-CORE connects two AccessPoint-PT devices and two wireless laptops. Each AP bridges a single VLAN over an access port.

| Network | Port | SSID | Channel | Gateway | Observed DHCP lease |
| --- | --- | --- | --- | --- | --- |
| Corporate VLAN 10 | Fa0/1 | AG-Corporate | 1 | 192.168.10.1/24 | 192.168.10.50 |
| Guest VLAN 20 | Fa0/2 | AG-Guest | 11 | 192.168.20.1/24 | 192.168.20.50 |

Both APs use WPA2-PSK/AES on 2.4 GHz. Use distinct disposable lab passphrases; no real credentials are required.

## Implementation
Configure VLANs 10 and 20, access ports as above, SVIs with the listed gateways, and enable ip routing. Enable PortFast on the AP-facing edge ports for this topology. Configure local DHCP pools for each /24, excluding .1–.49 and supplying the respective gateway. Associate laptops with their respective SSIDs and select DHCP.

After baseline testing, configure the following extended ACL:
```ios
access-list 110 permit udp any eq 68 any eq 67
access-list 110 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 110 permit ip 192.168.20.0 0.0.0.255 any
access-list 110 deny ip any any
interface vlan 20
 ip access-group 110 in
```
The intended inbound binding is absent from displayed running/startup configuration, despite functional evidence of enforcement. Do not treat this as a verified physical IOS behavior.

## Results
Two automatic DHCP leases observed; six baseline connectivity tests reported successful. Five post-ACL outcomes are consistent with 12 deny and four guest permit matches; three DHCP permit matches were also observed. User marked four project reopen checks complete. No external network, DNS service, physical RF measurements or actual switch reboot tested. The ACL is stateless and blocks guest replies to corporate-initiated pings.

- [Verification evidence](evidence/verification.md)
- [Troubleshooting](troubleshooting.md)

## Artifacts
![Logical topology](evidence/topology.png)

- [Download Packet Tracer project](packet-tracer/LAB-005_Wireless_Networking_and_Security.pkt)
- [Topology screenshot](evidence/topology.png)

Artifacts published. Binary credential inspection has not been independently performed.
