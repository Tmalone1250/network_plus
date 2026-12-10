# LAB-004 — Troubleshooting

## ACL-001 — Interface reporting inconsistent with functional enforcement

**Status:** Functional enforcement demonstrated; root cause and reboot persistence unresolved.

### Observed symptoms
Named HR_FILTER was created with five rules. After attempting inbound attachment on Vlan20, show ip interface vlan 20 reported "Inbound access list is not set". Running-config contained the ACL definition but not the interface binding.

### Investigation
1. Repeated the named ACL attachment and checked running configuration and interface output; binding remained absent.
2. Context-sensitive help for ip access-group HR_FILTER offered in and out, confirming syntax recognition but not implementation.
3. Created numbered extended ACL 100 with identical rules and issued inbound attachment on Vlan20. Interface output still reported no inbound ACL.
4. Tested actual traffic rather than relying solely on configuration reporting. HR-to-IT and HR-to-server pings failed, HR gateway ping and HTTP succeeded. ACL 100 displayed matching permit and deny counters.
5. Completed nine functional security tests, including failed IT/server-initiated pings to HR. Saved configuration; startup-config retained both ACL definitions but omitted binding.

### Interpretation
Numbered ACL enforcement is supported by functional results and counters despite contradictory interface reporting. A simulator representation/reporting limitation is plausible but not proven. Named ACL enforcement was not isolated by a functional test before switching to ACL 100. No claim of a physical Cisco IOS defect is made.

### Disposition
Retain topology and numbered ACL for the validated exercise. Preserve named ACL as diagnostic evidence. Do not treat saved ACL definitions alone as proof of persistent enforcement. Operator reported completion of project save/reopen steps; exact post-reopen test evidence and device reboot validation remain outstanding.

### Lessons
ACL definition, attachment, functional enforcement and persistence are separate checks. Stateless ACLs can block reply traffic even when the initiating packet is allowed. Compare baseline tests, actual traffic and rule counters before changing architecture.
