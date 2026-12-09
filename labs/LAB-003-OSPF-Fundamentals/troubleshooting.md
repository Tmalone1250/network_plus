# Troubleshooting

## OSPF-001 — Transit subnet mismatch (resolved)
Initial connected routes showed 10.0.0.0/24 rather than the intended /30. Both G0/1 masks were corrected to 255.255.255.252. Operator confirmed connected /30 routes and successful direct pings; final running configurations confirm the correction.

## OSPF-002 — Neighbor count discrepancy (open, nonblocking)
The OSPF interface brief showed 0/0 neighbors on both transit interfaces while neighbor tables showed FULL adjacency. Learned routes and bidirectional endpoint tests independently support functional routing within the simulation. A simulator reporting inconsistency is a hypothesis, not an established cause.

## OSPF-003 — CEF configuration difference (informational)
Router1 has no ip cef; Router2 has ip cef. Both passed connectivity tests. No CEF changes or performance comparison were performed.

## Lessons
Verify connected routes before enabling dynamic routing. Wildcard statements match local interface addresses; /30 corresponds to 0.0.0.3. Use neighbor tables, routing tables and endpoint tests together rather than relying on one command. DR/BDR elections on Ethernet are non-preemptive.
