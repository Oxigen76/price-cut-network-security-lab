![Price-Cut Network Security Lab · Cisco Packet Tracer](assets/banner.svg)

Can staff reach shared services while their departments stay isolated? What happens if a department loses its main uplink?

**Price-Cut** is a fictional retailer modelled in Cisco Packet Tracer 9.0.1. This academic lab uses four departments and a staff wireless network to explore both questions. It follows a packet from an access switch to the router, tests the filtering decision and traces the path when a link fails.

[Network design](docs/design.md) · [Device configurations](configs/README.md) · [Test results](docs/verification.md) · [Troubleshooting](docs/troubleshooting.md) · [Lessons and next steps](docs/lessons.md)

## What the tests showed

| Question | Recorded result | Evidence |
|---|---|---|
| Could one user segment ping another? | **20 of 20 directions blocked** between five sampled clients. Each matching deny rule counted four packets. | [Isolation matrix](assets/isolation.svg) · [Router counters](evidence/screenshots/acl-counters.png) |
| Could clients still reach shared services? | A client in each segment resolved the web hostname. Finance and Admin exchanged email. The FTP server refused an upload from a read-only account. | [Services](docs/verification.md#shared-services) · [FTP](docs/ftp.md) · [IoT](docs/iot.md) |
| Did the alternate path work? | In **five uplink tests**, clients could ping the gateway and web server after the alternate path stabilised. | [15 recorded phases](evidence/recovery.csv) |

## How the network fits together

![The router connects the server switch and DIST-SW1. Each department connects to both distribution switches. Admin also carries wireless traffic.](assets/topology.svg)

The router applies an inbound IPv4 access list to each user VLAN. A separate routed interface serves the shared subnet. Each department has a second uplink, but all five user segments still depend on one router and its connection to DIST-SW1.

## FTP file sharing and access control

Finance could download the file published by Admin. When Finance tried to upload a separate file with the same read-only account, the server accepted the login and refused the write with **550 Permission denied**.

[![Finance FTP session showing a successful login and a denied upload](evidence/screenshots/ftp-write-denied.png)](evidence/screenshots/ftp-write-denied.png)

[Review the permissions and transfer tests](docs/ftp.md) · [Nine recorded checks](evidence/file-transfer.csv)

## IoT integration and access control

From Admin PC7, the window control changed the simulated window in the topology. The two captures show the device above its control panel.

| Window open | Window closed |
|:---:|:---:|
| [![Open window and active portal control](evidence/screenshots/iot-window-open.png)](evidence/screenshots/iot-window-open.png) | [![Closed window and inactive portal control](evidence/screenshots/iot-window-closed.png)](evidence/screenshots/iot-window-closed.png) |

After filtering was applied, Admin could still see the door, window and camera. [See the camera output and what the portal test established](docs/iot.md).

## Why wireless traffic took a detour

The wireless VLAN appeared on the trunk’s allowed list, yet the second distribution switch reached the spanning-tree root **through the Admin access switch**. The path cost was 38. After the inter-switch link was restarted in the simulator, the direct path appeared with a cost of 4.

These values are spanning-tree path costs. The lab did not measure a change in latency. [Follow the diagnosis and check both ends of the trunk](docs/troubleshooting.md#wireless-took-a-detour).

## What I learned

A failed ping became useful once I could connect it to a specific rule counter. A successful ping needed context too. During the uplink tests, I checked which port was forwarding before recording a result. That gave me a way to distinguish an intended block from a broken path and to explain how traffic recovered.

The next checks are to repeat FTP and IoT access on the restored topology and verify that a saved copy opens with the expected state. The larger design question is how to remove the remaining single points of failure.

[Read the project retrospective and improvement plan](docs/lessons.md)

---

**Scope** · Academic simulation, December 2026. The records cover selected clients, staged tests and observed simulator behaviour. This repository contains configuration snapshots, command output and selected evidence. The simulator project, passwords and mailbox addresses are excluded. Usernames visible in the FTP examples belong to fictional lab accounts.
