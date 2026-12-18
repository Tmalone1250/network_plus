# LAB-007 — Verification Evidence

Evidence compiled from learner-provided Cisco Packet Tracer CLI excerpts and reported ping outcomes. These excerpts are selected, not a complete terminal transcript.

## Baseline and final routing

SW-CORE, `show ip route`:
```
C    192.168.10.0/24 is directly connected, Vlan10
C    192.168.20.0/24 is directly connected, Vlan20
```

`show interfaces trunk`:
```
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      99
Gig0/2      on           802.1q         trunking      99
Port        Vlans allowed on trunk
Gig0/1      10,99
Gig0/2      20,99
```
The access-switch trunk outputs match these allowlists and native VLAN. Running configurations confirm static trunks and nonegotiate.

## Port security: positive and negative controls

| Interface | Authorized MAC | Mode | Observed violation state | Violation count at test |
|---|---|---|---|---|
| SW-IT Fa0/1 | 00D0.BA93.748B (static) | Shutdown | Secure-shutdown; err-disabled | 1 |
| SW-IT Fa0/2 | 00D0.BAD4.C951 (sticky) | Restrict | Secure-up; connected | 4 |
| SW-HR Fa0/1 | 0050.0F23.04E8 (sticky) | Protect | Secure-up; connected | 0 |

Unauthorized test endpoint MAC: 0005.5E97.3EEA. Each secure table retained the legitimate address.

Shutdown observed logs:
```
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/1, putting Fa0/1 in err-disable state.
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0005.5E97.3EEA on port FastEthernet0/1.
```

Restrict output showed Last Source Address:Vlan 0005.5E97.3EEA:10, four violation counts and four matching port-security syslog entries. Protect output showed the unauthorized address in VLAN 20, zero violations in the counter, and four syslog entries in this simulator. Conventional protect behavior is silent; the Packet Tracer log observation is not generalized to hardware. Individual failed-ping outcomes for restrict/protect are not separately recorded. Following reconnection, the three legitimate secure MACs remained configured/learned, and authorized connectivity was restored.

## Unused-port isolation

| Switch | Disabled parking-lot interfaces | Count |
|---|---|---:|
| SW-CORE | Fa0/1–24 | 24 |
| SW-IT | Fa0/3–24, Gi0/2 | 23 |
| SW-HR | Fa0/2–24, Gi0/2 | 24 |
| Total | | 71 |

The supplied status outputs show these ports disabled in VLAN 999, with active endpoint and trunk links preserved. A test endpoint connected to SW-IT Fa0/3 was unable to ping (learner report); interface output showed administratively down.

## BPDU Guard

On SW-IT Fa0/3, temporarily remove port security, enable PortFast and BPDU Guard, and enable the port in VLAN 999. Connect a temporary switch. The recorded result:
```
Fa0/3     TEMP_BPDU_GUARD_TE err-disabled 999
%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port FastEthernet0/3 with BPDU Guard enabled. Disabling port.
%PM-4-ERR_DISABLE: bpduguard error detected on 0/3, putting 0/3 in err-disable state
```
CDP reported an access VLAN mismatch; explicit logs identify BPDU Guard as the err-disable cause. After disconnecting the test switch and clearing err-disable, Fa0/3 was restored to:
```ios
interface FastEthernet0/3
 description UNUSED_DISABLED
 switchport access vlan 999
 switchport mode access
 switchport nonegotiate
 switchport port-security
 shutdown
```

## Final continuity and root election

The eight listed checks passed after parking-lot hardening, and all pings were reported passing after BPDU Guard cleanup:
| Source | Destination | Expected | Reported |
|---|---|---|---|
| PC-IT-01 | 192.168.10.1 | Pass | Pass |
| PC-IT-01 | 192.168.10.11 | Pass | Pass |
| PC-IT-01 | 192.168.20.10 | Pass | Pass |
| PC-IT-02 | 192.168.10.1 | Pass | Pass |
| PC-IT-02 | 192.168.20.10 | Pass | Pass |
| PC-HR-01 | 192.168.20.1 | Pass | Pass |
| PC-HR-01 | 192.168.10.10 | Pass | Pass |
| PC-HR-01 | 192.168.10.11 | Pass | Pass |

SW-CORE `show spanning-tree` identifies itself as root for VLANs 10, 20 and 99, root MAC 0003.E431.D4E4, priorities 32778, 32788 and 32867 respectively. The topology has no redundant link; root election was observed, not deliberately enforced or failover-tested.

## Outstanding evidence

- Final saved-file reopen/persistence verification. The [Packet Tracer project](../packet-tracer/LAB-007_Layer_2_Security_and_Switch_Hardening.pkt) and [topology screenshot](topology.png) are included; binary execution was not independently tested.
- Independent knowledge assessment.
- No independent packet capture, real hardware validation, or time-correlated persistent syslog; timestamps were disabled in the supplied configuration.
