[Price-Cut](../README.md) / Device records

# Configuration and operating state

The filenames follow topology labels because the simulated switches share short IOS hostnames. The left column contains recorded running configurations. The right column contains later or accompanying read-only command output. Repeated separators and whitespace were normalised.

| Configuration | Role | Configuration date | Operational evidence · 27 Dec 2026 |
|---|---|---|---|
| [R-Pricecut](r-pricecut.cfg) | ISR4331 · routing, DHCP, IPv4 ACLs | 27 Dec | [Interfaces, ACLs and routes](../evidence/cli/r-pricecut.txt) |
| [DIST-SW1](dist-sw1.cfg) | 3650 · router-facing distribution | 26 Dec | [Trunks and STP 10/50](../evidence/cli/dist-sw1.txt) |
| [DIST-SW2](dist-sw2.cfg) | 3650 · secondary distribution | 26 Dec | [Trunks and STP 10/50](../evidence/cli/dist-sw2.txt) |
| [SW-FINANCE](sw-finance.cfg) | 2960 · VLAN 10 | 27 Dec | [Ports and STP](../evidence/cli/sw-finance.txt) |
| [SW-HR](sw-hr.cfg) | 2960 · VLAN 20 | 27 Dec | [Ports and STP](../evidence/cli/sw-hr.txt) |
| [SW-SALES](sw-sales.cfg) | 2960 · VLAN 30 | 27 Dec | [Ports and STP](../evidence/cli/sw-sales.txt) |
| [SW-ADMIN](sw-admin.cfg) | 2960 · VLANs 40 and 50 | 27 Dec | [Ports, trunks and both STP instances](../evidence/cli/sw-admin.txt) |
| [Server switch](sw-servers.cfg) | 3650 · server and IoT access | 27 Dec | [VLAN and port status](../evidence/cli/sw-servers.txt) |

## Reading the files

- The records come from Cisco Packet Tracer. They preserve the lab state, including generic hostnames, unused ports and simulator defaults. They are unsuitable as production templates.
- The distribution snapshots predate a diagnostic link restart. The later trunk and spanning-tree outputs establish the observed state on 27 December.
- VLAN membership and live port roles require the corresponding operational output. The snapshots alone do not contain the full simulator state, wireless settings or server objects.
- The router’s later ACL listing omits match counts on the deny lines. The [earlier counter capture](../evidence/screenshots/acl-counters.png) belongs to the staged isolation tests. Keep the two observations separate.
- Address assignments can change with DHCP. Use the client addresses in the relevant test register when comparing runs.

[Network and port map](../docs/design.md) · [Validation notes](../docs/verification.md)
