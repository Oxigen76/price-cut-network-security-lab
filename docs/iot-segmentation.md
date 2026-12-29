[Price-Cut](../README.md) / [Test results](verification.md) / IoT segmentation

# Why the camera disappeared from the portal

**27–29 December 2026 · Cisco Packet Tracer**

The new IoT network passed its first portal check. Then the router started filtering traffic from the devices and all three disappeared. Restoring registration required a specific exception for traffic to the same server that also hosts FTP. The lab could then check whether the two services received different treatment.

![The camera registration flow is permitted. A separate FTP probe from the temporary PC timed out.](../assets/iot-policy.svg)

[Router configuration](../configs/r-pricecut.cfg) · [Server switch](../configs/sw-servers.cfg) · [Observation register](../evidence/server-iot.csv)

## 1. Establish a working baseline

The four servers moved to VLAN 60. The door, camera and window moved to VLAN 70 and received addresses ending in .130, .131 and .132 respectively. These were DHCP leases. The [router interfaces](../evidence/screenshots/server-iot-gateways.png) came up and [the switch trunk](../evidence/screenshots/server-iot-trunk.png) forwarded both VLANs.

The [first camera capture](../evidence/screenshots/iot-before-filter.png) established that PC7 could display the image after migration and before filtering.

## 2. Identify the missing flow

The first nine-rule list allowed DHCP, DNS, web traffic and selected diagnostics. The portal lost its devices after the list was applied. The operator reported that removing the binding restored them. The [last rule recorded 466 matches](../evidence/screenshots/iot-first-acl.png). That total alone could not identify the missing protocol.

| Packet observed at the router | What the fields explained |
|---|---|
| [![Inbound packet from the camera to the registration server, TCP destination port 31000](../evidence/screenshots/iot-camera-packet.png)](../evidence/screenshots/iot-camera-packet.png) | **Source** · Camera at `10.10.10.131`<br><br>**Destination** · Registration server at `10.10.10.114`<br><br>**Transport** · TCP from 1068 to **31000**<br><br>The destination port was missing from the original list. The observed source port belonged to this connection. |

The revised list permits TCP from the IoT subnet to **one host on port 31000** before the final deny. This dependency was observed in Packet Tracer. Other IoT systems may use different protocols.

## 3. Check the corrected policy

The ten-rule list was checked before it was applied inbound on `Gi0/0/1.70`. The operator then confirmed that PC7 listed all three devices and that the window moved and returned to its original state.

A temporary PC on VLAN 70 provided a separate source for repeatable network tests. Its results describe that PC. The camera supplied the earlier packet trace.

| Test from 10.10.10.133 | Observation | Record |
|---|---|---|
| DHCP | The PC received a /28 lease, gateway .129 and resolver .116 after an initial reported failure of unknown cause. | [Lease](../evidence/screenshots/iot-test-lease.png) |
| Gateway and registration server | Each returned four replies to four requests. | [Two pings](../evidence/screenshots/iot-allowed.png) |
| Internal web name | The first lookup timed out before returning .117. One repeat returned .117 without a visible timeout. | [First lookup](../evidence/screenshots/iot-allowed.png) · [Repeat](../evidence/screenshots/iot-denied.png) |
| Finance, HR, Sales, Admin, wireless and web server | For each destination, the gateway returned four unreachable messages. No destination replied. | [Six denied probes](../evidence/screenshots/iot-denied.png) |
| FTP to .114 | The connection timed out before a login prompt. The earlier [Finance upload denial](ftp.md) occurred after login. | [FTP timeout](../evidence/screenshots/iot-ftp-timeout.png) |

[![IOT_IN shows nine permits and the final deny with packet counts](../evidence/screenshots/iot-counters.png)](../evidence/screenshots/iot-counters.png)

*The 28 December router snapshot shows 1,298 packet matches for TCP 31000 and 36 for the final deny. These totals span traffic from the subnet. They cannot count successful registrations or attribute every denied packet to a single test.*

## 4. Remove temporary access and record the limits

The operator reported removing the test PC. The [switch export](../configs/sw-servers.cfg) shows Gi1/0/7 back in access mode on the default VLAN with the port shut down. The [23 records](../evidence/server-iot.csv) include setup, observations, cleanup and a save report. Only selected screenshots are included.

The filter covers IPv4 entering the router from VLAN 70. User access towards the two new VLANs still needs separate controls.

## 5. Check the camera from Admin

On 29 December, PC7 again displayed all three devices and a camera image with the corrected list in place. The green indicators beside the names show registration. The controls below each name show the individual device state.

| 27 Dec · Before the IoT filter | 29 Dec · After the correction |
|:---:|:---:|
| [![PC7 displays a camera image before filtering](../evidence/screenshots/iot-before-filter.png)](../evidence/screenshots/iot-before-filter.png) | [![PC7 shows the door, window and camera online with the camera image visible](../evidence/screenshots/iot-after-filter.png)](../evidence/screenshots/iot-after-filter.png) |

The operator confirmed that the door responded, the window changed in the topology and the devices returned to their initial states. The [earlier router reading that day](../evidence/cli/r-pricecut-2026-12-29.txt) showed 541 matches for TCP 31000. That separate count predates the portal check and cannot be attributed to it.

[Compare the application checks](verification.md#service-checks-on-29-december)

[Security review](security-review.md) · [Earlier IoT controls](iot.md) · [Next steps](lessons.md#what-remains-in-the-current-lab)
