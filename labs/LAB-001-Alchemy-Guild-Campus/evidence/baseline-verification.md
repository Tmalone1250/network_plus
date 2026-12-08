# Baseline verification — 2026-12-07

Source: supplied Packet Tracer CLI outputs and operator-reported ping results. Not an independent simulator execution.

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
|10|Security_MDF|192.168.10.0/24|192.168.10.1|
|20|Marketing_Floor|192.168.20.0/24|192.168.20.1|
|29|VLAN0029|Unassigned|None|
|30|Product_Floor|192.168.30.0/24|192.168.30.1|
|40|Dev_Floor|192.168.40.0/24|192.168.40.1|
|50|Exec_Floor|192.168.50.0/24|192.168.50.1|

All five addressed SVIs up/up; VLAN29 up/up without IP. VLAN1 SVI administratively down.

| Main HQ port | CDP peer | Mode |
|---|---|---|
|Gi1/0/1|SW-Campus1 Gi1/0/1|Routed 10.0.1.5/30|
|Gi1/0/2|SW-Dev Gi0/1|Trunk|
|Gi1/0/3|SW-Product Gi0/1|Trunk|
|Gi1/0/4|SW-Marketing Fa0/3|Trunk|
|Gi1/0/5|SW-Security Gi0/1|Trunk|
|Gi1/0/6|SW-Executives Gi0/1|Trunk|
|Gi1/0/7|SW-Campus2 Gi1/0/1|Access VLAN1|

All seven connected, reported 100 Mbps full duplex. Trunks allow 1–1005; active and forwarding VLANs 1,10,20,29,30,40,50. PVST root varies by VLAN. Routing table contains connected/local routes only; no default route. OSPF process 1 area 0 active on five SVIs, zero neighbors; routed uplink absent.

## Endpoint evidence
Development PC: 192.168.40.15/24, gateway .40.1, DNS .40.250. Security PC: 192.168.10.10/24, gateway .10.1, no configured DNS. Both static.

Development PC: all five SVI gateway pings and DNS server ping reported successful. Security PC: pings to Development PC and DNS server reported successful.
DNS lookup returned dev.ag.lan → 192.168.40.205 from 192.168.40.250. Ping by name and by IP each returned 0/4 replies. ARP table contained .40.1 and .40.250 but no .40.205. Intended target suspected to be .250; not confirmed.
Nine of ten distinct functional checks passed (repeated diagnostics excluded). This is not comprehensive network coverage.
