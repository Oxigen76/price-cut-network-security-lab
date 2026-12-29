[Price-Cut](../README.md) / Requirements

# What the brief asked for

Price-Cut began as a university network-design case study in 2021. I later reworked the simulation and, in December 2026, tested and documented the version shown here. The requirements below are summarised in my own words. The original brief is university material and is not included.

**Met** means a recorded test supports the result within the stated scope. **Partly met** means some of the requirement is missing or untested. **Open** means it has not been demonstrated.

| Requirement | Status | What the lab shows |
|---|---|---|
| Finance, HR, Sales and Admin cannot reach each other | Met for sampled IPv4 ping tests | [Directional isolation tests](verification.md#isolation-between-users) |
| Staff wireless is a separate network, reaches the servers and cannot reach departments | Met for one sampled tablet | Separate subnet, blocked department pings and successful service checks. [Results](verification.md) |
| Web, email, DNS and shared-file services are available to all users | Partly met | All five segments resolved the web name on 29 December. Finance tested HTTP and HTTPS, exchanged email with Admin and downloaded the Admin file. Other clients had [earlier FTP checks](ftp.md). [Service coverage](verification.md#service-checks-on-29-december) |
| The shared file server also supports IoT information | Partly met | The [Admin portal](iot-segmentation.md#5-check-the-camera-from-admin) showed three registered devices and the camera image after filtering. Temperature sensing and stored sensor data were not tested. [IoT](iot.md) |
| Use `10.10.10.0/24` for the LAN and `192.168.221.0/24` for wireless | Met | [Address plan](design.md#address-plan) |
| 72 computers and three departmental printers | Partly met | The address plan has room for them. The simulation uses sample devices, and Sales needs more switch ports. [Capacity](lessons.md#from-a-classroom-model-to-a-physical-proposal) |
| Availability | Partly met | Five access-uplink recovery tests passed. The router, its trunks and the server switch remain single points of failure. [Recovery](verification.md#recovery-after-a-link-interruption) |
| Security | Partly met | The router filters traffic entering from users and IoT. Access to servers remains broad and the server VLAN has no inbound filter. [Security review](security-review.md) |
| Staff wireless can access the internet | Open | The lab has no external path, NAT or perimeter firewall |
| Network monitoring | Open | Checks used device commands and rule counters. No monitoring system or central log collection was verified |

[Network design](design.md) · [Test results](verification.md) · [Next steps](lessons.md#what-remains-in-the-current-lab)
