[Price-Cut](../README.md) / Network design

# From a staff device to a shared service

![Price-Cut logical topology and port map](../assets/topology.svg)

The diagram combines the recorded access paths with the server and IoT migration on 27–28 December. The [earlier simulator workspace](../evidence/screenshots/topology-packet-tracer.png) shows the clients on 25 December, before the trunk corrections and the split into VLANs 60 and 70.

## A worked example

Finance PC0 used `10.10.10.66/28` during the recovery test. The web server at `10.10.10.117` sits outside that subnet, so PC0 sends the packet to its gateway, `10.10.10.65`. Under normal conditions the frame leaves SW-FINANCE on Fa0/4, crosses DIST-SW1 and reaches router subinterface Gi0/0/0.10.

The Finance access list denies traffic to the other four user networks. Its final permit allows traffic from the Finance subnet to remaining destinations, including the server network. In the revised design the router forwards the packet through Gi0/0/1.60 to VLAN 60 on SW-SERVERS. If PC0 instead tries the HR client, the HR destination matches a deny rule before that final permit.

The five user lists still allow broad traffic towards both server and IoT networks. A future policy could specify the services each department needs and test permitted and denied operations separately.

## Address plan

| Segment | Access VLAN | Network | Gateway | Router interface |
|---|---:|---|---|---|
| Finance | 10 | 10.10.10.64/28 | 10.10.10.65 | Gi0/0/0.10 |
| HR | 20 | 10.10.10.96/28 | 10.10.10.97 | Gi0/0/0.20 |
| Sales | 30 | 10.10.10.0/26 | 10.10.10.1 | Gi0/0/0.30 |
| Admin | 40 | 10.10.10.80/28 | 10.10.10.81 | Gi0/0/0.40 |
| Staff wireless | 50 | 192.168.221.0/24 | 192.168.221.1 | Gi0/0/0.50 |
| Servers | 60 | 10.10.10.112/28 | 10.10.10.113 | Gi0/0/1.60 |
| IoT devices | 70 | 10.10.10.128/28 | 10.10.10.129 | Gi0/0/1.70 |

The [router](../configs/r-pricecut.cfg) has seven DHCP pools. Each excludes its gateway. The server pool also reserves the four static service addresses. All pools advertise the same DNS resolver. The [interface capture](../evidence/screenshots/server-iot-gateways.png) shows both new subinterfaces up. The [earlier routing table](../evidence/cli/r-pricecut.txt) shows six connected networks. The [29 December output](../evidence/cli/r-pricecut-2026-12-29.txt) shows seven, with separate routes for servers and IoT. The lab has no documented external path.

| Server | Address | Purpose in the lab |
|---|---|---|
| IoT and files | 10.10.10.114 | Device registration, portal and FTP |
| Mail | 10.10.10.115 | Simulated departmental mailboxes |
| DNS | 10.10.10.116 | Name resolution for the internal services |
| Web | 10.10.10.117 | Staff information page |

The door, camera and window received 10.10.10.130, .131 and .132 by DHCP during migration. The registration service stayed on .114 in VLAN 60. [See what changed when traffic crossed the router](iot-segmentation.md).

## Port map

| Edge device | Path via DIST-SW1 | Path via DIST-SW2 | VLANs |
|---|---|---|---|
| SW-FINANCE | Fa0/4 ↔ Gi1/0/2 | Fa0/5 ↔ Gi1/0/1 | 10, access |
| SW-HR | Fa0/4 ↔ Gi1/0/3 | Fa0/5 ↔ Gi1/0/2 | 20, access |
| SW-SALES | Fa0/4 ↔ Gi1/0/4 | Fa0/5 ↔ Gi1/0/3 | 30, access |
| SW-ADMIN | Fa0/4 ↔ Gi1/0/5 | Fa0/6 ↔ Gi1/0/4 | 40 and 50, trunk |

DIST-SW1 Gi1/0/6 and DIST-SW2 Gi1/0/5 form the inter-switch trunk. Its native VLAN is 1. Both ends report VLANs 10, 20, 30, 40 and 50 in forwarding state. DIST-SW1 Gi1/0/1 connects to the router. The AP attaches to SW-ADMIN Fa0/5 in VLAN 50.

On the other side of the router, Gi0/0/1 connects to [SW-SERVERS](../configs/sw-servers.cfg) Gi1/0/6. The [trunk capture](../evidence/screenshots/server-iot-trunk.png) shows VLANs 60 and 70 forwarding.

| SW-SERVERS ports | Role after testing |
|---|---|
| Gi1/0/1, Gi1/0/3–5 | Four server ports in VLAN 60 |
| Gi1/0/2, Gi1/0/8–9 | Three IoT ports in VLAN 70 |
| Gi1/0/7 | Temporary test port returned to the default VLAN and shut down |

The redundant links protect against selected access-link interruptions. A router outage, loss of either router trunk or failure of the server switch would affect services beyond the scope of these tests.

[Inspect the eight device snapshots](../configs/README.md) · [See test results](verification.md) · [Review the security gaps](security-review.md)
