[Price-Cut](../README.md) / Device records

# Configuration and operating state

The filenames follow topology labels because the simulated switches share short IOS hostnames. The left column contains recorded running configurations. The right column contains dated command output and captures. Repeated separators and whitespace were normalised.

| Configuration | Role | Configuration date | Operational evidence · December 2026 |
|---|---|---|---|
| [R-Pricecut](r-pricecut.cfg) | ISR4331 · routing, DHCP, IPv4 ACLs | 27 Dec | [27 Dec gateways](../evidence/screenshots/server-iot-gateways.png) · [28 Dec counters](../evidence/screenshots/iot-counters.png) · [29 Dec interfaces, routes and ACLs](../evidence/cli/r-pricecut-2026-12-29.txt) |
| [DIST-SW1](dist-sw1.cfg) | 3650 · router-facing distribution | 26 Dec | [Trunks and STP 10/50](../evidence/cli/dist-sw1.txt) |
| [DIST-SW2](dist-sw2.cfg) | 3650 · secondary distribution | 26 Dec | [Trunks and STP 10/50](../evidence/cli/dist-sw2.txt) |
| [SW-FINANCE](sw-finance.cfg) | 2960 · VLAN 10 | 27 Dec | [Ports and STP](../evidence/cli/sw-finance.txt) |
| [SW-HR](sw-hr.cfg) | 2960 · VLAN 20 | 27 Dec | [Ports and STP](../evidence/cli/sw-hr.txt) |
| [SW-SALES](sw-sales.cfg) | 2960 · VLAN 30 | 27 Dec | [Ports and STP](../evidence/cli/sw-sales.txt) |
| [SW-ADMIN](sw-admin.cfg) | 2960 · VLANs 40 and 50 | 27 Dec | [Ports, trunks and both STP instances](../evidence/cli/sw-admin.txt) |
| [Server switch](sw-servers.cfg) | 3650 · VLANs 60 and 70 | 28 Dec | [27 Dec trunk and VLANs](../evidence/screenshots/server-iot-trunk.png) · [29 Dec ports, trunk and STP](../evidence/cli/sw-servers-2026-12-29.txt) |

## Before and after the migration

The [router output](../evidence/cli/r-pricecut.txt) and [server switch output](../evidence/cli/sw-servers.txt) from earlier on 27 December show the original shared network. The configuration files above include the subsequent changes. The other six switch command records date from 27 December.

- R-Pricecut now routes VLANs 60 and 70 on separate subinterfaces and applies the corrected ten-rule IOT_IN list on VLAN 70.
- SW-SERVERS carries both VLANs on Gi1/0/6. The 28 December export also records the shutdown of the temporary access port Gi1/0/7.

## Configuration comparison on 29 December

All eight running configurations matched the listed snapshots after removing blank lines, separator lines, trailing spaces and line-ending differences. The comparison preserved command order and indentation. The dates in the table identify the original snapshots.

The router listed seven connected networks and seven local routes. The server switch forwarded VLANs 60 and 70 on Gi1/0/6 and reported Gi1/0/7 disabled. The [service checks](../docs/verification.md#service-checks-on-29-december) cover the same session. The exports establish the running state without identifying a specific saved project file.

## Reading the files

- The records come from Cisco Packet Tracer. They preserve the lab state, including generic hostnames, unused ports and simulator defaults. They are unsuitable as production templates.
- The distribution snapshots predate a diagnostic link restart. The later trunk and spanning-tree outputs establish the observed state on 27 December.
- VLAN membership and live port roles require the corresponding operational output. The snapshots alone do not contain the full simulator state, wireless settings or server objects.
- The pre-migration router ACL listing omits match counts on the deny lines. The [earlier counter capture](../evidence/screenshots/acl-counters.png) belongs to the staged isolation tests. Keep the two observations separate.
- Address assignments can change with DHCP. Use the client addresses in the relevant test register when comparing runs.

[Command guide](../docs/commands.md) · [Network and port map](../docs/design.md) · [Validation notes](../docs/verification.md)
