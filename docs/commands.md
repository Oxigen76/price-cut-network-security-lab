[Price-Cut](../README.md) / [Device records](../configs/README.md) / Command guide

# Key commands and why I used them

When the camera disappeared, the web page still opened. When a Finance ping succeeded, the backup link could still be idle. Each case needed a second check to explain the first result.

These six examples pair selected configuration lines with the commands and observations that helped diagnose the problem. They come from a Cisco Packet Tracer lab. The excerpts omit other settings and are intended for reading alongside the [full configurations](../configs/README.md).

[Camera registration](#camera-registration) · [VLAN trunk](#one-link-for-two-networks) · [HR addressing](#an-hr-client-in-the-wrong-subnet) · [Isolation](#a-blocked-ping) · [Redundancy](#the-backup-path) · [Shared services](#from-a-hostname-to-a-file)

## Camera registration

**Why did the page load while the devices disappeared?** The Admin browser reached the portal over HTTP. The camera opened a separate connection from VLAN 70 to the registration service in VLAN 60. Those packets entered the router on different interfaces.

**R-Pricecut · IoT gateway**

```text
interface GigabitEthernet0/0/1.70
 encapsulation dot1Q 70
 ip address 10.10.10.129 255.255.255.240
 ip access-group IOT_IN in
```

- `encapsulation dot1Q 70` associates this subinterface with frames tagged for VLAN 70. The tag is what identifies the VLAN on the trunk.
- `ip address` gives the devices their gateway at `10.10.10.129`. The mask places it in `10.10.10.128/28`.
- `ip access-group IOT_IN in` applies the named access control list (ACL) as packets arrive from IoT devices. The Admin browser request enters through the Admin subinterface.

**What changed.** The [camera packet](../evidence/screenshots/iot-camera-packet.png) showed TCP destination port 31000. These are the last two entries of the corrected `IOT_IN` list.

```text
 permit tcp 10.10.10.128 0.0.0.15 host 10.10.10.114 eq 31000
 deny ip any any
```

The first line permits TCP from the IoT subnet to one host on one destination port. The router checks entries in order and stops at the first match. Placing the exception above the final denial lets registration through. Earlier entries cover other permitted traffic, including DHCP and DNS.

**How I checked it.** On 29 December, `show access-lists` showed [541 matches on the registration rule](../evidence/cli/r-pricecut-2026-12-29.txt). That counts packets across the subnet. The [PC7 image](../evidence/screenshots/iot-after-filter.png) separately shows three registered devices and a visible camera image. In an earlier test with the corrected list, a temporary IoT PC [timed out before FTP login](../evidence/screenshots/iot-ftp-timeout.png) on that same server.

[Follow the failed change, rollback and retest](iot-segmentation.md)

## One link for two networks

**How did the server switch keep the two networks separate on one cable?** Four server ports belonged to VLAN 60 and three device ports to VLAN 70. The link to the router carried both.

**SW-SERVERS · Router uplink**

```text
interface GigabitEthernet1/0/6
 switchport trunk allowed vlan 60,70
 switchport mode trunk
```

`switchport mode trunk` lets the link carry multiple VLANs. The allowed list limits it to 60 and 70. At the router, separate subinterfaces handle each tag. I checked the link at both ends.

| Command | Where I looked | What the 29 December record showed |
|---|---|---|
| `show vlan brief` | [Server switch](../evidence/cli/sw-servers-2026-12-29.txt) | The access ports belonged to the intended VLANs. |
| `show interfaces trunk` | Server switch | Both VLANs appeared in the forwarding list on Gi1/0/6. |
| `show ip interface brief` | [Router](../evidence/cli/r-pricecut-2026-12-29.txt) | Both subinterfaces reported `up/up`. |
| `show ip route` | Router | The two connected routes were `10.10.10.112/28` and `10.10.10.128/28`. The local /32 entries represented the router’s own addresses. |

The distinction mattered elsewhere. The distribution trunk allowed wireless VLAN 50 while spanning tree used a [detour through Admin](troubleshooting.md#wireless-took-a-detour). I now check the forwarding list as well as the allowed list.

## An HR client in the wrong subnet

**Why could a PC with an IP address fail to reach its gateway?** On 22 December an HR PC had `10.10.10.69/28` and gateway `10.10.10.97`. The address fell inside Finance. I checked the link and the address assignment separately.

**DIST-SW2 · Secondary link to HR**

```text
interface GigabitEthernet1/0/2
 switchport access vlan 20
 switchport mode access
```

The distribution end had been in VLAN 1. Access mode carries one untagged data VLAN here. Assigning VLAN 20 matched [the HR end on Fa0/5](../configs/sw-hr.cfg).

**R-Pricecut · Existing HR pool**

```text
ip dhcp pool hr
 network 10.10.10.96 255.255.255.240
 default-router 10.10.10.97
 dns-server 10.10.10.116
```

`network` selects the HR subnet. `default-router` tells clients where to send traffic for other networks. `dns-server` tells them where to resolve names. The router also excludes the gateway from the addresses it can lease.

**How I checked it.** After the [lease renewals](lessons.md#22-december--an-hr-client-with-a-finance-address), three HR clients each received four gateway replies. In the later check, `ipconfig /all` showed HR PC2 on `10.10.10.100/28` with the expected gateway and resolver. The [29 December sample](verification.md#connectivity-by-segment) records the new address separately.

## A blocked ping

**Did the Finance rule actually block the request to HR?** The first two entries of the [Finance list](../configs/r-pricecut.cfg) explain how a client can obtain a lease and still be prevented from reaching HR.

```text
ip access-list extended FINANCE_IN
 permit udp any eq bootpc any eq bootps
 deny ip 10.10.10.64 0.0.0.15 10.10.10.96 0.0.0.15
```

The UDP exception allows a DHCP request before the client has an address. The next line matches Finance as the source and HR as the destination. Each `0.0.0.15` is a wildcard mask. It lets the four host bits vary, so the rule covers each /28 subnet.

On 25 December, the [Finance client](../evidence/screenshots/blocked-finance-hr.png) received four unreachable messages from its gateway. The [router counters](../evidence/screenshots/acl-counters.png) showed four matches on sequence 20 of `FINANCE_IN`. The later 29 December output has no count displayed on that line. The [isolation register](../evidence/isolation.csv) preserves the date and direction of each test.

## The backup path

**Which cable carried the successful ping?** Both Finance uplinks showed `connected` in `show interfaces status`. The command `show spanning-tree vlan 10` identified the forwarding path for Finance.

| On SW-FINANCE | Fa0/4 | Fa0/5 | Root path cost |
|---|---|---|---|
| [Before interruption](../evidence/cli/sw-finance.txt) | Root · forwarding | Alternate · blocked | 19 |
| [Primary interrupted](../evidence/screenshots/finance-alternate.png) | Link down | Root · forwarding | 23 |
| [Primary restored](../evidence/screenshots/finance-restored.png) | Root · forwarding | Alternate · blocked | 19 |

Spanning tree kept one path blocked to avoid a switching loop. Once the alternate path settled, the [gateway and web host](../evidence/screenshots/finance-pings.png) each returned four replies. The path cost describes how spanning tree selected the path. The test left the interruption duration unmeasured.

## From a hostname to a file

**How far did each check get?** These client commands come from separate checks on 29 December. The web host and the file server have different addresses.

| Client command | What it checked | Result |
|---|---|---|
| `nslookup price-cut.co.uk` | Can the configured DNS server resolve the internal web name? | All five sampled clients received `10.10.10.117`. |
| `ping 10.10.10.117` | Does the web host answer ICMP? | Finance received three replies, then four on repeat. Finance also opened the site over HTTP and HTTPS in the browser. |
| `put test29.txt` | Can Admin publish a new file? | The transfer completed and `dir` listed 25 bytes on the FTP server. |
| `get test29.txt` | Can Finance retrieve the file? | Finance downloaded 25 bytes and confirmed the text matched. |
| `put finance-upload-test.txt` | Can the same reader account write a different file? | Login succeeded. The server returned `550 Permission denied` for the upload. |

The last result was the expected outcome. A reader could retrieve the published file while the server refused a write. The IoT test stopped earlier, before the server presented a login prompt.

[FTP evidence](ftp.md#transfer-after-migration) · [Service register](../evidence/service-checks.csv) · [What I learned](lessons.md) · [Back to the overview](../README.md)
