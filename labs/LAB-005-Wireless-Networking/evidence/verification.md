# Verification evidence

## Observed CLI evidence
Fa0/1 in VLAN 10; Fa0/2 in VLAN 20. Both ports and SVIs up/up. Routing table contains connected 192.168.10.0/24 and 192.168.20.0/24; no default route.
DHCP bindings: 192.168.10.50 and 192.168.20.50, automatic. Each pool reports one lease. Running configuration confirms both exclusion ranges .1–.49 and correct default-router settings.

## Functional tests
Baseline: user reported all tests working: each laptop to both gateways and the opposite laptop (six tests).
Post-policy expected outcomes: guest to own gateway permitted; guest to corporate gateway and laptop denied; corporate to own gateway permitted; corporate to guest laptop ping fails because reply is denied. Counters support these outcomes; individual ping transcripts were not supplied.

ACL 110 final displayed matches:
- DHCP UDP bootpc to bootps: 3
- Guest to corporate deny: 12
- Remaining guest permit: 4
- Explicit default deny: no count displayed

Total displayed matches: 19. Counters do not independently prove every individual test outcome.

## Persistence
Copy running-config startup-config returned [OK]. Both displayed configurations 2035 bytes, matching content, with ACL definition but no interface binding. User marked DHCP renewal and four project reopen checks complete (association, valid guest address, guest gateway reachable, corporate laptop unreachable). Individual renewal/reopen transcripts not supplied. Device reboot persistence not established.

## Limitations
No independent simulator execution; no external connectivity, DNS, RF performance, enterprise authentication or exhaustive ACL protocol testing. WPA2/AES settings observed in screenshots; final SSID update user reported.
