# Verification evidence

## Baseline
Both local gateway pings returned 4/4 replies. Both remote endpoint pings returned 0/4 replies with destination host unreachable messages. Routing tables contained only connected and local routes, with no default route. Initial transit prefix was /24; operator subsequently confirmed /30 and successful router-to-router pings.

## OSPF
Selected CLI evidence (unnecessary device identifiers omitted):

| Router | Neighbor ID | State | Neighbor address | Interface |
|---|---|---|---|---|
| Router1 | 2.2.2.2 | FULL/BDR | 10.0.0.2 | G0/1 |
| Router2 | 1.1.1.1 | FULL/DR | 10.0.0.1 | G0/1 |

```text
Router1: O 192.168.20.0 [110/2] via 10.0.0.2, GigabitEthernet0/1
Router2: O 192.168.10.0 [110/2] via 10.0.0.1, GigabitEthernet0/1
```

Both protocol outputs confirm process 1, one normal area, passive G0/0, correct LAN and transit wildcard statements and distance 110. Running configurations confirm /24 LANs, /30 transit, unique router IDs, and no static routes.

## End-to-end results
| Direction | Sent | Received | Loss | Average RTT |
|---|---:|---:|---:|---:|
| PC1 to PC2 | 4 | 4 | 0% | 6 ms |
| PC2 to PC1 | 4 | 4 | 0% | 6 ms |

Traceroute PC1 to PC2: 192.168.10.1 → 10.0.0.2 → 192.168.20.10.
Traceroute PC2 to PC1: 192.168.20.1 → 10.0.0.1 → 192.168.10.10.

Both traces completed. Echo replies reported TTL 126. These are simulator measurements, not physical network performance benchmarks.

## Limitations
Interface brief reports 0/0 neighbors on both transit interfaces despite FULL neighbor tables and learned routes. Cause unverified. Startup configuration and saved project have not been inspected. No convergence or failover benchmark was performed.
