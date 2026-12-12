# LAB-006 — DHCP Relay & Centralized Network Services

Completed December 12, 2026 | Cisco Packet Tracer | Functionally validated

## Objective
Implement centralized DHCP and DNS on a dedicated server across routed VLANs in a fictional Alchemy Guild network. Demonstrate failure before relay, then successful dynamic addressing and name resolution. Independently research IOS syntax and correct configuration errors.

![Completed topology](topology.png)

[Packet Tracer project](LAB-006_DHCP_Relay_and_Centralized_Network_Services.pkt) · [Verification](evidence/verification.md) · [Troubleshooting](troubleshooting.md)

## Architecture
One Cisco 3560-24PS multilayer core, three 2960-24TT access switches, two PCs and one Server-PT.

| VLAN | Network | Gateway | Endpoint |
|---|---|---|---|
| 10 IT | 192.168.10.0/24 | 192.168.10.1 | PC-IT: DHCP .50 |
| 20 HR | 192.168.20.0/24 | 192.168.20.1 | PC-HR: DHCP .50 |
| 30 SERVERS | 192.168.30.0/24 | 192.168.30.1 | SRV-INFRA: static .250 |
| 99 NATIVE | None | None | Native trunk VLAN |

Core Fa0/1, Fa0/2 and Fa0/3 connect respectively to SW-IT, SW-HR and SW-SRV Fa0/1. Each trunk permits only its department VLAN and 99. Each access switch Fa0/2 belongs to its department VLAN.

## Implementation
Core routing enabled, VLAN 1 SVI shut down, VLANs 10/20/30 SVIs configured with the gateways above. No default route is needed in this isolated simulation.

Relay configuration:
```ios
service dhcp
interface vlan 10
 ip helper-address 192.168.30.250
interface vlan 20
 ip helper-address 192.168.30.250
```

| Server pool | Start | Mask | Gateway | DNS | Maximum users |
|---|---|---|---|---|---|
| IT_POOL | 192.168.10.50 | 255.255.255.0 | 192.168.10.1 | 192.168.30.250 | 205 |
| HR_POOL | 192.168.20.50 | 255.255.255.0 | 192.168.20.1 | 192.168.30.250 | 205 |

DNS A record: infra.ag.lan → 192.168.30.250 (learner-reported configuration and validation).

The relay identifies the originating subnet through DHCP gateway address information (giaddr), enabling the server to select the appropriate pool. DORA is Discover, Offer, Request, Acknowledgment.

## Results
Both clients failed DHCP before relay and obtained correct addresses, gateways and DNS settings afterward. CLI output confirms helper addresses, connected routes and removal of local DHCP configuration. Connectivity, DNS and save/reopen checks were reported successful by the learner.

## Scope
Simulation only; no production network, internet access, ACL enforcement, DHCP snooping or redundancy testing. Packet-level giaddr and all DORA fields were not independently captured. The default serverPool remains unused; its editability across versions was not independently verified. Binary project execution and physical hardware behavior were not independently tested.
