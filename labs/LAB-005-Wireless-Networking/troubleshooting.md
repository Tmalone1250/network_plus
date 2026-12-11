# Troubleshooting record

| ID | Observation | Disposition |
| --- | --- | --- |
| WLAN-001 | DHCP pool output reports two excluded addresses per pool, while running config specifies 49 per subnet | Initial leases .50 support intended exclusions; full range not exhaustively tested. Reporting discrepancy open. |
| WLAN-002 | Initial CORPORATE pool output showed guest subnet | Subsequent output and running config show correct separate subnets. Resolved; cause unconfirmed. |
| WLAN-003 | Inbound ACL reported not set; running/startup config omit binding | ACL counters and functional observations support enforcement; project reopen checks user-confirmed. Root cause and actual device reboot persistence unverified. |

Additional observations: SVIs initially up/down because VLANs lacked active member ports; assigning AP-facing ports resolved this. Both APs initially displayed Default SSID; user updated SSIDs and wireless associations became visible. CLI abbreviation typos were corrected without configuration changes.

The ACL is stateless, not a stateful firewall. Separate SSIDs and VLANs do not alone prevent routed communication. Simulator reporting inconsistencies are not established physical Cisco IOS defects.
