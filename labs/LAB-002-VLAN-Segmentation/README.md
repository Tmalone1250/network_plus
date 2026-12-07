# LAB-002 — VLAN Segmentation & Inter-VLAN Routing

**Status:** Completed — functional tests passed  
**Date:** December 7, 2026  
**Environment:** Cisco Packet Tracer (simulated network)  
**Topics:** VLANs, 802.1Q trunking, native VLANs, SVI routing, CDP, spanning tree, Cisco IOS

## Objective

Segment IT and HR end devices into separate Layer 2 broadcast domains, then enable controlled **Layer 3 forwarding** between the subnets using switch virtual interfaces (SVIs) on a Cisco multilayer switch.

## Topology

```text
                 CORE-SW
                Cisco 3560
         VLAN10 SVI: 192.168.10.1/24
         VLAN20 SVI: 192.168.20.1/24
                     |
            Gi0/1 — 802.1Q trunk
         Allowed: 10,20,99; native: 99
                     |
                ACCESS-SW
                Cisco 2960
           /        |       \        \
         PC0       PC1      PC2      PC3
    10.10/24   10.11/24 20.10/24 20.11/24
            VLAN 10             VLAN 20
            IT dept.            HR dept.
```

**Full host IPs:**

| Host | VLAN | Address | Mask | Default gateway |
| --- | ---: | --- | --- | --- |
| PC0 | 10 (IT) | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 10 (IT) | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 20 (HR) | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 20 (HR) | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |

An additional VLAN **99** serves as the 802.1Q native VLAN on the inter-switch trunk. Its use does not imply that it is a user-data or management VLAN.

### Device inventory

- 1 × Cisco Catalyst 3560-24PS multilayer switch (`CORE-SW`)
- 1 × Cisco Catalyst 2960-24TT access switch (`ACCESS-SW`)
- 4 × Packet Tracer PCs (`PC0`–`PC3`)
- 1 × inter-switch trunk, 4 × access connections

## Implementation outline

> The following commands document the intended configuration consistent with the lab walkthrough and observed verification. They are **not a byte-for-byte export** from the uploaded .pkt project. See [evidence](evidence/verification.md) for independently supplied CLI output.

**Both switches: create the VLAN database entries.**

```cisco
configure terminal
vlan 10
 name IT
vlan 20
 name HR
vlan 99
 name NATIVE
end
```

**ACCESS-SW: configure PC-facing access ports.**

```cisco
configure terminal
interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10
interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20
end
```

**Both switches: configure the inter-switch trunk.**

```cisco
configure terminal
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 no shutdown
end
```

On the 3560 model used here, the additional command `switchport trunk encapsulation dot1q` was accepted before `switchport mode trunk`. The 2960 used 802.1Q without this command.

**CORE-SW only: create SVIs and enable IP routing.**

```cisco
configure terminal
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
ip routing
end
```

## Verification and results

| Test | Observed outcome |
| --- | --- |
| PC0 → PC1 (within VLAN 10) | 4/4 echo replies |
| PC2 → PC3 (within VLAN 20) | 4/4 echo replies |
| Between VLAN 10 and 20 **before** L3 routing | Communication blocked by segmentation |
| CORE-SW routing table | Connected routes to `192.168.10.0/24` (Vlan10) and `192.168.20.0/24` (Vlan20) |
| PC0 → PC2 **after** routing | First attempt 0/4, subsequent attempt 3/4 |
| PC2 → PC0 **after** routing | First attempt 0/4, subsequent attempt 4/4 |
| Trunk configuration | 802.1Q trunking, native VLAN 99, VLANs 10/20/99 allowed and active |
| STP forwarding | Subsequent trunk output included VLANs 10/20/99 |

A successful reply from another VLAN used **TTL 127**, compared with **TTL 128** within a VLAN, consistent with crossing one Layer 3 hop. An initial ping timeout can occur during address resolution, but **ARP was not captured during that event**, so its exact cause is unverified.

The output `Gateway of last resort is not set` is expected in this isolated lab: no internet/default route was required for routing between directly connected VLANs.

## Troubleshooting record

1. An initial `show interfaces trunk` output listed `none` under “VLANs allowed and active in management domain.”
2. `show vlan brief` on CORE-SW exposed the root cause: VLANs 10, 20, and 99 were missing from its database.
3. A CDP `NATIVE_VLAN_MISMATCH` warning appeared while CORE-SW used native VLAN 99 and the peer advertised VLAN 1. Both ports were configured with native VLAN 99.
4. Following VLAN creation and convergence, the trunk reported the VLANs active and later forwarding.
5. Creating the SVIs and enabling `ip routing` allowed cross-VLAN traffic.

See the [full troubleshooting case study](troubleshooting.md).

## Review commands

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show spanning-tree
show running-config
```

## Artifacts

- **Packet Tracer file:** `LAB-002_VLAN_Segmentation_InterVLAN_Routing.pkt` (created and saved; GitHub binary upload pending)
- **Topology screenshot:** `topology.png` (captured; GitHub binary upload pending)
- **Observed CLI/ping evidence:** [verification.md](evidence/verification.md)

## Security notes

VLANs isolate Layer 2 broadcast domains but **do not by themselves enforce inter-VLAN access policies once routing is enabled**. This demo intentionally enabled routing without ACLs; a later network-defense lab will add and test explicit access policies.

This exercise demonstrates simulator proficiency and troubleshooting, not production deployment experience.
