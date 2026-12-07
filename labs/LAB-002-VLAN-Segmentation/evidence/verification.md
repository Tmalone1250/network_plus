# LAB-002 — Verification Evidence

**Source:** CLI and ping transcripts supplied during the December 7, 2026 Packet Tracer session. This document is an edited summary of actual observed output; it is not an exported running configuration.

## Verified L3 routing state (CORE-SW)

```text
CORE-SW#show ip route
Gateway of last resort is not set

C    192.168.10.0/24 is directly connected, Vlan10
C    192.168.20.0/24 is directly connected, Vlan20
```

These connected routes show that the multilayer switch recognized both VLAN interfaces as routed networks.

## VLAN 10: PC0 traffic

```text
PC0> ping 192.168.10.11

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Replies: TTL=128

PC0> ping 192.168.20.10      [first post-routing attempt]
Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)

PC0> ping 192.168.20.10      [repeat attempt]
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
Successful replies: TTL=127
```

## VLAN 20: PC2 traffic

```text
PC2> ping 192.168.20.11
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Replies: TTL=128

PC2> ping 192.168.10.10      [first post-routing attempt]
Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)

PC2> ping 192.168.10.10      [repeat attempt]
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Successful replies: TTL=127
```

**Interpretation:** Same-VLAN traffic passed before routing. Cross-VLAN traffic was initially blocked during the isolation test; after SVI routing was enabled, repeated cross-VLAN ping attempts received replies in both directions. The initial post-routing failures were not fully diagnosed. A TTL decrement from 128 to 127 is consistent with a routed hop.

## Trunk verification (ACCESS-SW)

An initial output reported:

```text
Port        Mode  Encapsulation  Status    Native vlan
Gig0/1      on    802.1q         trunking  99

Port        Vlans allowed on trunk
Gig0/1      10,20,99

Port        Vlans allowed and active in management domain
Gig0/1      10,20,99

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      none
```

A later output on ACCESS-SW reported:

```text
Port        Mode  Encapsulation  Status    Native vlan
Gig0/1      on    802.1q         trunking  99

Port        Vlans allowed on trunk
Gig0/1      10,20,99

Port        Vlans allowed and active in management domain
Gig0/1      10,20,99

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      10,20,99
```

**Caution:** The two outputs presented together in the session both carried an `ACCESS-SW#` prompt, so the latter is documented as an ACCESS-SW observation rather than independent proof of both switches' forwarding-state output. Successful two-way routed pings also substantiate end-to-end operation.

## Additional evidence to export from Packet Tracer

For stronger independent reproducibility, add exact device-generated output for `show running-config`, `show ip interface brief`, and `show spanning-tree`. Those outputs were requested but not provided in the conversation, so they are **not claimed as verified evidence here**.
