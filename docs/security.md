[Price-Cut](../README.md) / Security

# What is protected, and what is not

The lab tests one control in depth: IPv4 filtering between user segments. This page places that control beside the weaknesses that remain, so a reader can judge the design without searching through the configurations.

Three labels are used. **Tested** means a recorded result exists. **Configured** means the setting appears in a device record. **Gap** means the control is absent or was not checked.

## Controls in place

| Control | Status | Evidence |
|---|---|---|
| Departments and staff wireless use separate VLANs and subnets | Configured | [Address plan](design.md#address-plan) |
| Traffic between the five user segments is denied on entry to the router | Tested with ICMP, 20 of 20 directions | [Client and router evidence](verification.md#isolation-between-users) |
| Each user access list permits only its own source subnet, apart from DHCP requests | Configured. Spoofed sources were not tested | [Router configuration](../configs/r-pricecut.cfg) |
| Department trunks carry only VLANs 40 and 50. The inter-switch trunk carries the five user VLANs | Configured | [SW-ADMIN](../configs/sw-admin.cfg) · [DIST-SW1](../configs/dist-sw1.cfg) |
| FTP separates a publisher from a reader | Tested. The reader upload was refused | [FTP checks](ftp.md) |
| The default FTP account was removed | Tested. A new session was rejected | [Rejected login](../evidence/screenshots/ftp-default-rejected.png) |

## The most important gap

**Servers and IoT devices can start connections towards every department.**

The router applies an inbound list to each user interface. `Gi0/0/1`, which serves the shared subnet, has none. There is also no outbound list on the user interfaces. A packet from the camera to a Finance PC would therefore meet no filter, and the reply would match the final permit in `FINANCE_IN`.

This follows from the [router configuration](../configs/r-pricecut.cfg). It has not been demonstrated with a test. It matters because the user segments are isolated from each other, while a compromised shared device could still reach all of them.

The planned change has two parts:

1. Add an inbound list on `Gi0/0/1`. Permit the replies that the services need, then deny new traffic towards the user subnets.
2. Move IoT devices to their own VLAN, away from the DNS, mail, web and file servers.

These lists are stateless, so the reply rules need care. DNS, mail, web, FTP and the IoT portal must all be checked again after the change.

## Other gaps

| Area | Current state | Next step |
|---|---|---|
| Access to shared services | Every user segment can reach every port on the shared subnet, including the IoT portal | Permit only the services that each segment needs |
| Device administration | No enable secret, local users or SSH in the recorded configurations. The remote lines have no password set | Add named accounts, SSH and a management VLAN |
| Switch access ports | No port security, DHCP snooping, PortFast or BPDU Guard. Unused ports remain enabled | Protect client ports and shut down unused ones |
| Spanning-tree root | All priorities are at their default. DIST-SW1 became root through its lower bridge address | Set DIST-SW1 as primary root and DIST-SW2 as secondary |
| Encryption | FTP and the tested IoT portal session send data in clear text | Use encrypted alternatives where the platform supports them |
| VLAN 1 | Used by the server switch and as the native VLAN on trunks | Move servers to a dedicated VLAN and use an unused native VLAN |
| IPv6 | Filtering was not tested | Decide whether IPv6 is needed, then filter or disable it |
| Logging | No central log collection was verified | Send device logs to a server and confirm an event arrives |

## A note on passwords

Price-Cut is a fictional company and every account exists only inside the simulator. The [FTP account screen](../evidence/screenshots/ftp-accounts.png) is shown in full, including its placeholder passwords, because it is the clearest record of the permissions.

**A real password should never appear in a screenshot, a document or a repository.** In a working environment I would:

- use long, unique passwords kept in a password manager
- hide credentials before saving or sharing a capture
- replace any password that has been exposed, because deleting the file does not remove it from Git history
- choose a service that encrypts the login, which FTP does not

[Test results](verification.md) · [Lessons and next steps](lessons.md)
