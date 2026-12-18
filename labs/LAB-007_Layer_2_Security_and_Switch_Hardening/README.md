# LAB-007 — Layer 2 Security & Switch Hardening

Completed December 17, 2026 | Cisco Packet Tracer | Functionally validated

Independent knowledge assessment pending. This is a fictional educational simulation, not a production deployment.

## Objective

Build and harden a small routed departmental network, compare all three port-security violation modes, isolate unused interfaces, and validate endpoint BPDU Guard without interrupting legitimate connectivity.

[Verification evidence](evidence/verification.md) · [Troubleshooting](troubleshooting.md)

![LAB-007 topology](evidence/topology.png)

[Packet Tracer project](packet-tracer/LAB-007_Layer_2_Security_and_Switch_Hardening.pkt) · [Topology screenshot](evidence/topology.png)

## Architecture

One multilayer core (SW-CORE, Cisco 3560) and two access switches (SW-IT and SW-HR, Cisco 2960).

| VLAN | Name | Network | Gateway |
|---|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 99 | NATIVE | None | None |
| 999 | PARKING_LOT | None | None |

| Endpoint | Access port | Address |
|---|---|---|
| PC-IT-01 | SW-IT Fa0/1 | 192.168.10.10/24 |
| PC-IT-02 | SW-IT Fa0/2 | 192.168.10.11/24 |
| PC-HR-01 | SW-HR Fa0/1 | 192.168.20.10/24 |

Core Gi0/1 connects to SW-IT Gi0/1; core Gi0/2 connects to SW-HR Gi0/1. Both are static 802.1Q trunks with native VLAN 99, DTP disabled, and allowed lists 10,99 and 20,99 respectively. VLAN 1 SVI is shut down; core routing and VLAN 10/20 SVIs are enabled. VLAN 999 is excluded from trunks and has no routed SVI.

## Implementation

- Force endpoint and unused interfaces into static access mode; disable trunk negotiation.
- Configure SW-IT Fa0/1 for one statically configured secure MAC and shutdown violation behavior.
- Configure SW-IT Fa0/2 for one sticky secure MAC and restrict behavior.
- Configure SW-HR Fa0/1 for one sticky secure MAC and protect behavior.
- Place all 71 unused switch interfaces in VLAN 999, administratively shut them down, and label them UNUSED_DISABLED. SW-IT also enables port security on unused ports.
- Enable PortFast and BPDU Guard on the three legitimate endpoint ports; keep normal spanning-tree operation on inter-switch trunks.
- Use an isolated temporary VLAN 999 access interface on SW-IT for the BPDU Guard validation; restore its original disabled configuration afterward.

## Results

All eight final connectivity checks were reported successful. CLI evidence confirms the shutdown violation and recovery; restrict recorded four violations while remaining secure-up; protect remained secure-up and recorded zero counter increments. Packet Tracer emitted protect-mode violation syslog messages despite the conventional silent behavior; this simulator observation is documented separately. An unauthorized device on a disabled parking-lot port failed connectivity. A temporary test switch triggered BPDU Guard and err-disable on SW-IT Fa0/3; the interface was returned to administrative shutdown. SW-CORE was observed as the STP root for VLANs 10, 20 and 99.

## Scope and limitations

Inter-VLAN routing was intentionally permitted. This is not proof of inter-department access-control isolation, malicious MAC spoofing resistance, real hardware behavior or redundant-link convergence. No root-priority tuning or Root Guard configuration was demonstrated. No independent packet capture or binary inspection was performed. Protect/restrict test logs and counters are available; separate unauthorized ping results for each are not explicitly established by the supplied record. Final saved-file reopen/persistence is pending confirmation. The independent knowledge assessment is pending.
