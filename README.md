![Price-Cut Network Security Lab · Cisco Packet Tracer](assets/banner.svg)

**Price-Cut** is a fictional retailer modelled in Cisco Packet Tracer 9.0.1. The lab explores how to isolate departments, restore service access after an uplink failure and restrict what a connected camera can reach.

[Network design](docs/design.md) · [Device configurations](configs/README.md) · [Test results](docs/verification.md) · [Security review](docs/security-review.md) · [Lessons and next steps](docs/lessons.md)

## When filtering broke the IoT portal

The door, window and camera disappeared from the portal when the router applied the first IoT access list. A packet from the camera revealed a missing dependency on **TCP 31000**. The revised list allowed that traffic to the registration server. An FTP connection from a test PC in the same VLAN still timed out before login.

[![The router permits camera registration traffic while an FTP connection from the test PC times out.](assets/iot-policy.svg)](docs/iot-segmentation.md)

[Follow the diagnosis and retest](docs/iot-segmentation.md) · [Inspect the camera packet](evidence/screenshots/iot-camera-packet.png) · [View the router counters](evidence/screenshots/iot-counters.png)

## What the tests showed

The lab uses seven IPv4 subnets and six inbound access lists. The results combine several sessions from 25–28 December 2026.

| Question | Recorded result | Evidence |
|---|---|---|
| Could one user segment ping another? | **20 of 20 directions blocked** between five sampled clients. The router answered each attempt with *Destination host unreachable* and the matching deny rule counted four packets. | [Isolation matrix](assets/isolation.svg) · [Client results](docs/verification.md#isolation-between-users) · [Router counters](evidence/screenshots/acl-counters.png) |
| Could clients still reach shared services? | A client in each segment resolved the web hostname. Finance and Admin exchanged email. The FTP server refused an upload from a read-only account. | [Services](docs/verification.md#shared-services) · [FTP](docs/ftp.md) · [IoT](docs/iot.md) |
| Did the alternate path work? | In **five uplink tests**, clients could ping the gateway and web server after the alternate path stabilised. | [15 recorded phases](evidence/recovery.csv) |
| What could the IoT test PC reach? | Two permitted ping targets replied. The gateway rejected probes to five user clients and the web host. DNS resolved after an initial timeout. | [27–28 Dec observations](evidence/server-iot.csv) |

## How the network fits together

![A dedicated trunk connects the router to servers on VLAN 60 and IoT devices on VLAN 70. Each department connects to both distribution switches. Admin also carries wireless traffic.](assets/topology.svg)

Four departments and staff wireless use VLANs 10–50. The other router trunk carries **servers on VLAN 60** and **IoT devices on VLAN 70**. Each department has a second uplink, but all five user segments still depend on one router and its link to DIST-SW1. [See the address plan and port map](docs/design.md).

## FTP file sharing and access control

Finance could download the file published by Admin. When Finance tried to upload a separate file with the same read-only account, the server accepted the login and refused the write with **550 Permission denied**.

[![Finance FTP session showing a successful login and a denied upload](evidence/screenshots/ftp-write-denied.png)](evidence/screenshots/ftp-write-denied.png)

[Review the permissions and transfer tests](docs/ftp.md) · [Nine recorded checks](evidence/file-transfer.csv)

## Earlier IoT control tests

On 25 December, the window control on Admin PC7 opened and closed the simulated window. The two captures show the device above its control panel.

| Window open | Window closed |
|:---:|:---:|
| [![Open window and active portal control](evidence/screenshots/iot-window-open.png)](evidence/screenshots/iot-window-open.png) | [![Closed window and inactive portal control](evidence/screenshots/iot-window-closed.png)](evidence/screenshots/iot-window-closed.png) |

Admin could still see all three devices after the user filters were applied on 26 December. [See the original portal tests](docs/iot.md) and [the later VLAN 70 checks](docs/iot-segmentation.md).

## Why wireless traffic took a detour

The wireless VLAN appeared on the trunk’s allowed list, yet the second distribution switch reached the spanning-tree root **through the Admin access switch**. The path cost was 38. After the inter-switch link was restarted in the simulator, the direct path appeared with a cost of 4.

These values are spanning-tree path costs. The lab did not measure a change in latency. [Follow the diagnosis and check both ends of the trunk](docs/troubleshooting.md#wireless-took-a-detour).

## What I learned

A failed ping became useful once I could connect it to a specific rule counter. A successful ping needed context too. During the uplink tests, I checked which port was forwarding before recording a result. That gave me a way to distinguish an intended block from a broken path and to explain how traffic recovered.

The IoT change taught me to check which connections a device actually opens before tightening a rule. The portal loaded over HTTP, yet the camera also needed a separate connection for registration.

**Next step** · Reopen a saved copy and repeat the application checks. Pilot a narrower user policy in Finance, where the current rules still allow broad access towards servers and IoT devices.

[Read the project retrospective and improvement plan](docs/lessons.md)

---

**Scope** · Academic simulation based on a 2021 university case study, reworked and tested in December 2026. The [requirements page](docs/requirements.md) shows what is met and what is still open. The records cover selected clients, staged tests and observed simulator behaviour. This repository contains configuration snapshots, command output and selected evidence. The simulator project and mailbox addresses are excluded. The company is fictional, and the FTP usernames and placeholder passwords shown exist only in the simulator. [Real credentials should never be published](docs/security-review.md#a-note-on-passwords).
