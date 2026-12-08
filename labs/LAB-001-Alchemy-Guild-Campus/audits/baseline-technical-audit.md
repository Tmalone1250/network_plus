# Baseline technical audit

| ID | Finding | Assessment / proposed next action |
|---|---|---|
|CAN-001|OSPF network 10.0.1.0/30 does not match routed interface 10.0.1.5/30|Confirmed mismatch; use 10.0.1.4/30 statement in future revision; verify peer configuration and adjacency.|
|CAN-002|Gi1/0/7 secondary campus link is access VLAN1|Incomplete routed redundancy; design and validate second uplink.|
|CAN-003|Trunks allow VLANs 1–1005|Review and restrict allowed VLANs according to design.|
|CAN-004|Native VLAN1|Review dedicated native VLAN and peer consistency.|
|CAN-005|VLAN29 has no documented purpose or IP|Investigate; not inherently a fault.|
|CAN-006|PVST roots vary with default priorities|Define intentional root placement; validate convergence.|
|CAN-007|No inter-VLAN ACLs in supplied Main HQ config|Design least-privilege policies; validate permitted and denied flows.|
|CAN-008|Original Type 5 enable secret|Removed from public running/startup configs; original hash omitted.|
|CAN-009|Marketing trunk retains access VLAN20 setting|Review redundant setting; trunk currently operational.|
|CAN-010|No DHCP relay on SVIs|Future requirement only if DHCP server is off-subnet.|
|CAN-011|DNS A record resolves to unreachable .205|Confirmed symptom; likely stale/wrong record, intended .250 not conclusively established.|
|CAN-012|Security PC has no configured DNS resolver|Confirmed configuration gap; configure appropriate resolver in future services phase.|

Additional observations: all connected Main HQ ports report 100 Mbps despite gigabit capability; cause unverified. OSPF passive departmental interfaces are a future design improvement. No functional repairs performed during baseline audit.
