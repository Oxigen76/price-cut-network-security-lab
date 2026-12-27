[Price-Cut](../README.md) / Network design

# From a staff device to a shared service

![Price-Cut logical topology and port map](../assets/topology.svg)

The [Packet Tracer workspace](../evidence/screenshots/topology-packet-tracer.png) shows the same network with its simulated clients. That capture dates from 25 December, before the trunk and spanning-tree corrections, so its link colours do not show the final port states.

## A worked example

Finance PC0 used `10.10.10.66/28` during the recovery test. The web server at `10.10.10.117` sits outside that subnet, so PC0 sends the packet to its gateway, `10.10.10.65`. Under normal conditions the frame leaves SW-FINANCE on Fa0/4, crosses DIST-SW1 and reaches router subinterface Gi0/0/0.10.

The Finance access list denies traffic to the other four user networks. Its final permit allows traffic from the Finance subnet to remaining destinations, including the server network. The router forwards the packet through Gi0/0/1. The server switch uses VLAN 1 locally. If PC0 instead tries the HR client, the HR destination matches a deny rule before that final permit.

This design leaves broad access to the shared subnet. A future policy could specify the services each department needs and test permitted and denied operations separately.

## Address plan

| Segment | Access VLAN | Network | Gateway | Router interface |
|---|---:|---|---|---|
| Finance | 10 | 10.10.10.64/28 | 10.10.10.65 | Gi0/0/0.10 |
| HR | 20 | 10.10.10.96/28 | 10.10.10.97 | Gi0/0/0.20 |
| Sales | 30 | 10.10.10.0/26 | 10.10.10.1 | Gi0/0/0.30 |
| Admin | 40 | 10.10.10.80/28 | 10.10.10.81 | Gi0/0/0.40 |
| Staff wireless | 50 | 192.168.221.0/24 | 192.168.221.1 | Gi0/0/0.50 |
| Servers and IoT | 1 | 10.10.10.112/28 | 10.10.10.113 | Gi0/0/1 |

The router provides six DHCP pools. Each excludes its gateway. The server pool also reserves the four static service addresses. All pools advertise the same DNS resolver. The [routing table](../evidence/cli/r-pricecut.txt) shows six connected networks, six local routes and no default route. The tested services are internal.

| Server | Address | Purpose in the lab |
|---|---|---|
| IoT and files | 10.10.10.114 | Device registration, portal and FTP |
| Mail | 10.10.10.115 | Simulated departmental mailboxes |
| DNS | 10.10.10.116 | Name resolution for the internal services |
| Web | 10.10.10.117 | Staff information page |

## Port map

| Edge device | Path via DIST-SW1 | Path via DIST-SW2 | VLANs |
|---|---|---|---|
| SW-FINANCE | Fa0/4 ↔ Gi1/0/2 | Fa0/5 ↔ Gi1/0/1 | 10, access |
| SW-HR | Fa0/4 ↔ Gi1/0/3 | Fa0/5 ↔ Gi1/0/2 | 20, access |
| SW-SALES | Fa0/4 ↔ Gi1/0/4 | Fa0/5 ↔ Gi1/0/3 | 30, access |
| SW-ADMIN | Fa0/4 ↔ Gi1/0/5 | Fa0/6 ↔ Gi1/0/4 | 40 and 50, trunk |

DIST-SW1 Gi1/0/6 and DIST-SW2 Gi1/0/5 form the inter-switch trunk. Its native VLAN is 1. Both ends report VLANs 10, 20, 30, 40 and 50 in forwarding state. DIST-SW1 Gi1/0/1 connects to the router. The AP attaches to SW-ADMIN Fa0/5 in VLAN 50.

The redundant links protect against selected access-link interruptions. A router outage, loss of the only router trunk or failure of the server switch would affect services beyond the scope of these tests.

[Inspect the eight device snapshots](../configs/README.md) · [See test results](verification.md) · [Review the security gaps](security.md)
