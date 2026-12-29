[Price-Cut](../README.md) / Security

# Security review

The router filters IPv4 arriving from five user segments and the IoT network. The direction matters. A test from the IoT network tells us little about what a user can send towards a camera.

**Tested** means a recorded result exists for the stated sample. **Configured** means the setting appears in a device record. The remaining gaps include controls that are missing or still need verification.

## Controls in place

| Control | Status | Evidence |
|---|---|---|
| Departments and staff wireless use separate VLANs and subnets | Configured | [Address plan](design.md#address-plan) |
| Traffic between the five user segments is denied on entry to the router | Tested with ICMP, 20 of 20 directions | [Client and router evidence](verification.md#isolation-between-users) |
| Each user access list permits only its own source subnet, apart from DHCP requests | Configured. Spoofed sources were not tested | [Router configuration](../configs/r-pricecut.cfg) |
| Department trunks carry only VLANs 40 and 50. The inter-switch trunk carries the five user VLANs | Configured | [SW-ADMIN](../configs/sw-admin.cfg) · [DIST-SW1](../configs/dist-sw1.cfg) |
| Servers and IoT devices are on separate routed VLANs | Configured and observed | [Trunk](../evidence/screenshots/server-iot-trunk.png) · [Gateways](../evidence/screenshots/server-iot-gateways.png) |
| IOT_IN filters IPv4 entering Gi0/0/1.70 | Tested with a temporary PC, a camera packet and router counters | [Diagnosis and retest](iot-segmentation.md) |
| FTP separates a publisher from a reader | Tested on 26 and 29 December. The reader upload was refused both times | [FTP checks](ftp.md) |
| The default FTP account was removed | Tested. A new session was rejected | [Rejected login](../evidence/screenshots/ftp-default-rejected.png) |

## IoT policy

The [router export](../configs/r-pricecut.cfg) contains nine permits followed by a deny for all other IPv4 traffic entering from VLAN 70.

| Permitted flow | Observed evidence |
|---|---|
| DHCP client to server | Test lease and six packet matches |
| DNS over UDP or TCP to .116 | Three UDP matches and a successful lookup after an initial timeout. TCP was not separately verified. |
| TCP 80, 443 and 31000 to .114 | Camera packet and 1,298 matches for TCP 31000. The other two ports are configured exceptions. |
| Echo requests to .129 and .114 | Four replies from each target |
| Echo replies to the Admin subnet | Configured exception for diagnostics |

On 28 December the [final deny](../evidence/screenshots/iot-counters.png) recorded 36 packets in aggregate. This stateless list filters routed traffic from IoT. Traffic within one VLAN stays on the switch.

## The most important gap

**All five user lists still permit broad access towards VLANs 60 and 70.** They deny other user networks and then allow remaining destinations from their own subnet. The IoT list can restrict replies. A permitted outbound packet alone cannot establish whether a whole session works.

The server subinterface Gi0/0/1.60 has no inbound list. The four servers share VLAN 60, and the registration and FTP services share one host. Traffic between those servers never crosses the router. These are observations from the configuration. Server-initiated connections to clients have not been tested.

### Proposed server VLAN tests

**Planned.** The December service checks started on user devices. A reply from a web server shows that it can answer a browser request. Whether that server can open a new connection to a workstation is a separate question.

| Stage | What to do in Packet Tracer | Evidence to keep |
|---|---|---|
| Before filtering | From each of the four servers, test one client in Finance, HR, Sales, Admin and staff wireless. Start with ICMP and test a service where the client supports one. | Record the source, destination, protocol and observed outcome. Mark unsupported tests separately. |
| Filter traffic from servers | Save a rollback copy. Identify required replies and any legitimate connections that servers must initiate. Apply a trial inbound ACL on `Gi0/0/1.60` with the Finance policy unchanged. | Keep the proposed rules, their order and the interface binding. Document any flows that a stateless ACL cannot distinguish. |
| Repeat the same tests | Compare each result with the intended policy and the previous run. Check the matching rule counters and investigate unexpected timeouts. | Pair the endpoint result with the change in the relevant counter. A timeout alone leaves the cause unresolved. |
| Recheck shared services | Repeat the [application checks](verification.md#service-checks-on-29-december). Include a mail round trip, an FTP download and refused write, and the camera image and device controls. | Record DNS and web results alongside the application outcomes. Roll back if a required service fails. |

This filter would cover routed traffic entering from the server VLAN. Traffic between servers on the same VLAN stays outside its scope.

### Proposed Finance pilot

This is a proposed policy. No new Finance restrictions have been applied in the documented configuration.

| Service | Intended behaviour | How to verify |
|---|---|---|
| DHCP, DNS, web and mail | Preserve leases, DNS to .116, web to .117 and mail to .115 | Compare a lease, a lookup, page loads and a mail round trip before and after the change |
| Shared files | Keep authorised access to .114 | Observe the FTP data connection as well as TCP 21, verify a download and repeat the refused upload |
| IoT management | Reserve the portal for Admin and restrict direct user access to devices | Check Finance denial alongside successful Admin control and device registration |
| Department isolation | Preserve the existing user boundaries | Repeat the directional tests and compare router counters |

Use the [29 December service checks](verification.md#service-checks-on-29-december) as the baseline. Save a rollback copy before the pilot. Repeat the application checks and confirm the camera image before extending the policy to other segments.

## Other gaps

| Area | Current state | Next step |
|---|---|---|
| Access to shared services | The user lists permit traffic to both new subnets | Permit only the services that each segment needs |
| Device administration | No enable secret, local users or SSH in the recorded configurations. The remote lines have no password set | Add named accounts, SSH and a management VLAN |
| Switch access ports | No port security, DHCP snooping, PortFast or BPDU Guard. Many unused ports remain enabled | Protect client ports and shut down unused ones |
| Spanning-tree root | All priorities are at their default. DIST-SW1 became root through its lower bridge address | Set DIST-SW1 as primary root and DIST-SW2 as secondary |
| Encryption | FTP and the tested IoT portal session send data in clear text | Use encrypted alternatives where the platform supports them |
| VLAN 1 | Still the native VLAN on documented trunks and the default for unused ports | Review native VLANs and isolate unused ports |
| IPv6 | Filtering was not tested | Decide whether IPv6 is needed, then filter or disable it |
| Logging | No central log collection was verified | Send device logs to a server and confirm an event arrives |

## A note on passwords

Price-Cut is a fictional company and every account exists only inside the simulator. The [FTP account screen and its caption](ftp.md#ftp-account-permissions) explain why the two example passwords are visible in this university lab.

**A real password should never appear in a screenshot, a document or a repository.** The following practices apply to real systems.

- use long, unique passwords kept in a password manager
- hide credentials before saving or sharing a capture
- replace any password that has been exposed, because deleting the file does not remove it from Git history
- choose a service that encrypts the login, which FTP does not

[Test results](verification.md) · [Lessons and next steps](lessons.md)
