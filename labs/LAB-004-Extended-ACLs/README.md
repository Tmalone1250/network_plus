# LAB-004 — Extended ACLs & Network Access Control

**Platform:** Cisco Packet Tracer | **Date:** December 9, 2026 | **Status:** Functional validation complete; artifacts published; reboot persistence unverified.

## Objective
Implement departmental VLAN segmentation, restricted trunks, inter-VLAN routing and protocol-specific IPv4 access control. Establish a working baseline before applying a restrictive HR policy.

## Topology and addressing
Cisco 3560-24PS SW-CORE connects directly to three Cisco 2960-24TT access switches.

| Zone | VLAN | Core port | Access switch | Endpoint /24 | Gateway |
|---|---|---|---|---|---|
| IT | 10 | Fa0/1 | SW-IT | 192.168.10.10 | 192.168.10.1 |
| HR | 20 | Fa0/2 | SW-HR | 192.168.20.10 | 192.168.20.1 |
| Servers | 30 | Fa0/3 | SW-SRV | 192.168.30.250 | 192.168.30.1 |

Each access switch uses Fa0/1 as uplink and Fa0/2 as endpoint port. Native VLAN 99 has no routed gateway. All trunks use 802.1Q and allow only the respective departmental VLAN and VLAN 99.

## Implementation
Create VLANs 10, 20, 30 and 99 on the core. Create the relevant departmental VLAN and VLAN 99 on each access switch. Configure core trunks using dot1q encapsulation, trunk mode, native VLAN 99 and allowed lists 10,99; 20,99; 30,99 respectively. Match the native and allowed VLAN settings on each access switch uplink. Configure Fa0/2 in access mode with its departmental VLAN and PortFast.

Configure core SVIs with the gateway addresses above, /24 masks, no shutdown and global ip routing. Configure static endpoint addresses and gateways. Enable HTTP on SRV. Verify baseline connectivity before applying filtering.

## Extended ACL
The initial named ACL HR_FILTER and subsequent numbered ACL 100 use equivalent rules. The numbered ACL produced observed packet matches and expected traffic behavior.

```text
access-list 100 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.250 eq 80
access-list 100 deny icmp 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 permit icmp 192.168.20.0 0.0.0.255 host 192.168.20.1
access-list 100 deny ip any any
interface vlan 20
 ip access-group 100 in
```

The attachment command was issued, but interface reporting did not show the ACL. See the troubleshooting report. This stateless policy blocks HR replies to IT and server-initiated pings; it is not a stateful firewall or a same-VLAN isolation mechanism.

## Results
11/11 baseline and 9/9 post-ACL tests passed as reported by the operator. ACL 100 displayed 25 cumulative matches (9 permit-rule matches and 16 deny-rule matches). Both ACL definitions appear in startup-config, but the interface binding does not.

- [Verification evidence](evidence/verification.md)
- [Troubleshooting](troubleshooting.md)

## Artifacts
- [Topology screenshot](evidence/topology.png)
- [Packet Tracer project](packet-tracer/LAB-004-Extended_ALCs_and_NACs.pkt)

Both artifacts are published on main. Repository file metadata verified; binary confidentiality and simulator execution were not independently inspected. This is an educational simulation, not a production deployment. Evidence is operator-provided; independent simulator execution was not performed.

## Related work
Builds on [LAB-002](../LAB-002-VLAN-Segmentation/README.md) and informs future campus hardening in [LAB-001](../LAB-001-Alchemy-Guild-Campus/README.md).
