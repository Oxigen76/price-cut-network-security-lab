![Price-Cut Network Security Lab · Cisco Packet Tracer](assets/banner.svg)

**Price-Cut** is a fictional retailer modelled in Cisco Packet Tracer 9.0.1. The lab explores how to isolate departments, restore service access after an uplink failure and restrict what a connected camera can reach.

[Network design](docs/design.md) · [Device configurations](configs/README.md) · [Test results](docs/verification.md) · [Security review](docs/security-review.md) · [Lessons and next steps](docs/lessons.md)

## When filtering broke the IoT portal

The door, window and camera disappeared from the portal when the router applied the first IoT access list. A packet from the camera revealed a missing dependency on **TCP 31000**. The revised list allowed that traffic to the registration server. An FTP connection from a test PC in the same VLAN still timed out before login.

[![The router permits camera registration traffic while an FTP connection from the test PC times out.](assets/iot-policy.svg)](docs/iot-segmentation.md)

[Follow the diagnosis and retest](docs/iot-segmentation.md) · [Inspect the camera packet](evidence/screenshots/iot-camera-packet.png) · [View the router counters](evidence/screenshots/iot-counters.png)

## What the tests showed

The lab uses seven IPv4 subnets and six inbound access lists. The results combine several sessions from 25–29 December 2026.

| Question | Recorded result | Evidence |
|---|---|---|
| Could one user segment ping another? | **20 of 20 directions blocked** between five sampled clients. The router answered each attempt with *Destination host unreachable* and the matching deny rule counted four packets. | [Isolation matrix](assets/isolation.svg) · [Client results](docs/verification.md#isolation-between-users) · [Router counters](evidence/screenshots/acl-counters.png) |
| Could clients still reach shared services? | On **29 December**, all five clients resolved the web name. Finance opened the portal over HTTP and HTTPS, exchanged mail with Admin and downloaded a new file. | [Service checks](docs/verification.md#service-checks-on-29-december) · [FTP](docs/ftp.md) · [IoT](docs/iot.md) |
| Did the alternate path work? | In **five uplink tests**, clients could ping the gateway and web server after the alternate path stabilised. | [15 recorded phases](evidence/recovery.csv) |
| What could the IoT test PC reach? | Two permitted ping targets replied. The gateway rejected probes to five user clients and the web host. DNS resolved after an initial timeout. | [27–28 Dec observations](evidence/server-iot.csv) |

## How the network fits together

![A dedicated trunk connects the router to servers on VLAN 60 and IoT devices on VLAN 70. Each department connects to both distribution switches. Admin also carries wireless traffic.](assets/topology.svg)

Four departments and staff wireless use VLANs 10–50. The other router trunk carries **servers on VLAN 60** and **IoT devices on VLAN 70**. Each department has a second uplink, but all five user segments still depend on one router and its link to DIST-SW1. [See the address plan and port map](docs/design.md).

## FTP file sharing and access control

On 26 December, Finance downloaded a file published by Admin. When Finance tried to upload a separate file with the same read-only account, the server accepted the login and refused the write with **550 Permission denied**.

[![Finance FTP session showing a successful login and a denied upload](evidence/screenshots/ftp-write-denied.png)](evidence/screenshots/ftp-write-denied.png)

The 29 December retest confirmed the same permissions after migration. Finance downloaded the new 25-byte file, verified its contents and again received a 550 response on upload.

[Review the permissions and transfer tests](docs/ftp.md) · [26 Dec · Nine original checks](evidence/file-transfer.csv) · [29 Dec · Transfer and write refusal](docs/ftp.md#transfer-after-migration)

## Camera access before and after filtering

The first filter interrupted device registration. Once the router allowed TCP 31000 to the registration server, Admin PC7 could again display all three devices and the camera image.

| 27 Dec · Before the IoT filter | 29 Dec · After the correction |
|:---:|:---:|
| [![PC7 displays a camera image before filtering](evidence/screenshots/iot-before-filter.png)](evidence/screenshots/iot-before-filter.png) | [![PC7 shows the door, window and camera online with the camera image visible](evidence/screenshots/iot-after-filter.png)](evidence/screenshots/iot-after-filter.png) |

The operator also tested the door and window and restored the initial device states. [Compare the original controls](docs/iot.md) · [Review the corrected policy](docs/iot-segmentation.md)

## Why wireless traffic took a detour

The wireless VLAN appeared on the trunk’s allowed list, yet the second distribution switch reached the spanning-tree root **through the Admin access switch**. The path cost was 38. After the inter-switch link was restarted in the simulator, the direct path appeared with a cost of 4.

These values are spanning-tree path costs. The lab did not measure a change in latency. [Follow the diagnosis and check both ends of the trunk](docs/troubleshooting.md#wireless-took-a-detour).

## What I learned

### From a university brief to a working network

In 2021, Price-Cut gave me a practical way to learn subnetting. Sales needed room for 52 PCs and a printer, while the smaller departments needed far fewer addresses. I could fit them into the [address plan](docs/design.md#address-plan). When I revisited the design in December 2026, I counted the physical ports. The Sales subnet had room to spare, but the switch had only 24 FastEthernet ports, two already in use for uplinks. That changed how I check a design against a brief.

### What went wrong when I returned to the lab

In HR, a PC had a Finance address and an HR gateway. All four pings failed. I checked both ends of the link, corrected a VLAN mismatch and checked the router’s DHCP pool. After renewing their leases, three HR clients could each reach the gateway. I now check what a client actually received before changing the router.

Finance taught me a different lesson. A ping worked after I corrected the backup link, but the primary link was still available. I had to [interrupt the primary and follow the forwarding port](docs/troubleshooting.md#following-the-backup-path) to show that the backup carried traffic.

### What I now check after a change

My first IoT filter left the portal accessible and the device list empty. Rolling back restored the devices. A camera packet showed me which connection I had missed. After correcting the rule, I checked that a test PC on the IoT network still could not connect to FTP. From Admin, I could see the camera image and operate the door and window.

I came away with two questions to ask before tightening a rule. **What must keep working? What should fail?** For Finance, that meant downloading the file Admin had just published and seeing the server refuse a write from the same reader account.

[Read the full retrospective](docs/lessons.md) · [How I recovered the mail service](docs/lessons.md#recovering-the-mail-service) · [What the tests still leave open](docs/lessons.md#what-remains-in-the-current-lab)

## Key commands and why I used them

| Command | Question it helped answer |
|---|---|
| `encapsulation dot1Q 70` | [How do two VLANs share a link?](docs/commands.md#one-link-for-two-networks) The tag identifies IoT traffic. |
| `ip access-group IOT_IN in` | [Why did the camera disappear?](docs/commands.md#camera-registration) The first filter blocked registration traffic arriving from IoT. |
| `show access-lists` | [What blocked Finance traffic to HR?](docs/commands.md#a-blocked-ping) The deny rule matched all four requests. |
| `show spanning-tree vlan 10` | [Did the backup take over?](docs/commands.md#the-backup-path) The root port moved from Fa0/4 to Fa0/5 and back. |

[Explore all six examples](docs/commands.md) · [HR addressing](docs/commands.md#an-hr-client-in-the-wrong-subnet) · [DNS and FTP checks](docs/commands.md#from-a-hostname-to-a-file)

## Next steps

The router has no inbound access list on the server VLAN. Connections initiated by servers towards user devices remain untested.

1. **Test from the servers.** Record which connections each server can initiate towards a sample client in each department and on staff wireless.
2. **Pilot an inbound filter on VLAN 60.** Define which traffic is required, including replies to clients, then apply the [proposed server policy](docs/security-review.md#proposed-server-vlan-tests) on a lab copy.
3. **Repeat the tests.** Compare allowed and denied traffic with the original results. Recheck DNS, HTTP and HTTPS, email, FTP permissions and IoT controls against the [29 December results](docs/verification.md#service-checks-on-29-december).

The [Finance pilot](docs/security-review.md#proposed-finance-pilot) covers the opposite direction. It would restrict which services Finance users can reach on the server and IoT networks.

---

**Scope** · Academic simulation based on a 2021 university case study, reworked and tested in December 2026. The [requirements page](docs/requirements.md) shows what is met and what is still open. The records cover selected clients, staged tests and observed simulator behaviour. This repository contains configuration snapshots, command output and selected evidence. The simulator project and mailbox addresses are excluded. The company is fictional, and the FTP usernames and placeholder passwords shown exist only in the simulator. [Real credentials should never be published](docs/security-review.md#a-note-on-passwords).
