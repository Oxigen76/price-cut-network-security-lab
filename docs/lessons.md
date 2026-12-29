[Price-Cut](../README.md) / Project retrospective

# What I learned from Price-Cut

In 2021, the university brief asked me to design a network for a fictional retailer. Four departments needed to share services while remaining separate. When I returned to Price-Cut in December 2026, I had an old report, a saved simulation and a chance to find out which parts of the design still worked. Some of my most useful lessons came from the changes that broke something.

[University brief](#the-university-brief) · [Rebuilding the network](#rebuilding-the-network) · [Testing the controls](#testing-the-controls-i-added) · [Next steps](#what-remains-in-the-current-lab)

## The university brief

The [case study](requirements.md) described a retailer with 72 computers, three printers, four departments and staff wireless. Finance needed access to shared files. Sales needed enough addresses for 52 PCs. Staff on wireless needed to reach servers while remaining separate from the departments. Those requirements gave me a reason to learn how subnet sizes, VLANs and routing fit together.

Take Sales. A /26 gives 62 usable addresses. With 52 PCs, a printer and a gateway, that leaves eight. The arithmetic worked. Counting switch ports later exposed a different constraint. Two of the 24 FastEthernet ports carried uplinks, leaving 22 for local devices. I had answered the addressing question and still had a [physical capacity problem](#from-a-classroom-model-to-a-physical-proposal).

The shared services also gave me two questions that I initially treated as one. Where should the router send a packet? Which users should be able to do something with it once it arrives? The file server eventually gave me a way to test both.

## Rebuilding the network

The original report grouped DNS with IoT and web with email. Some department labels also conflicted. I used the brief to recover the intended behaviour, then checked interfaces, leases and switch ports to build the [current network map](design.md). The current lab has separate DNS, web and mail hosts. File sharing and IoT registration still share one host.

The following examples come from the December 2026 session notes. Links point to selected captures and test records where available. Client addresses refer to the particular test session and can change with DHCP.

### 22 December · an HR client with a Finance address

One HR PC had `10.10.10.69/28` and a gateway of `10.10.10.97`. It received no replies to four pings. The address belonged to the Finance subnet. A second HR PC also had an address outside HR, and a laptop had no usable Ethernet address.

I found two things to check. The secondary link used VLAN 20 at the HR end and VLAN 1 at the distribution end. I corrected the distribution port. The router’s HR interface was already up, with the expected gateway and a DHCP pool for that subnet. I renewed the leases and checked each client again.

The three clients received addresses ending in .102, .103 and .104. All three received four replies from the HR gateway. Assigning a static address to one PC would have left the other two clients and the DHCP question unresolved. I now compare the address, mask and gateway on more than one client when a department reports a fault.

### 24–25 December · following the settings to the client

Moving DNS to its own server left a Sales PC querying the old address. I could see the correct record on the new server while the PC kept timing out. After a lease renewal the client resolved the web name. I also found that the server DHCP pool advertised the IoT host as the gateway and omitted DNS. I corrected both options and checked the settings received by the devices.

That experience changed my order of checks. I start with the settings the client received, ask the resolver for the name, then open the page by name. Each step answers a different question. The [29 December results](verification.md#service-checks-on-29-december) record name resolution in all five user segments and browser checks from Finance.

### Recovering the mail service

On 25 December, the simulator window became unavailable while I was preparing to test the return message. When I reopened the project, the mail settings I had just configured were missing. The cause of the interruption remains unknown.

I rebuilt the server addressing, mail domain, accounts and client settings. Finance still failed to retrieve mail. Correcting the username resolved the POP3 login error. I sent a message from Admin and checked that the reply reached the Admin inbox. On 29 December I repeated the exchange starting from Finance.

That interruption changed what I count as a checkpoint. A successful send is useful, a reply in the original inbox is stronger evidence, and a repeat from an identified saved copy answers a further question about recovery. The [eight matching exports](../configs/README.md) cover the network devices. Mail accounts and messages live elsewhere in the simulation.

## Testing the controls I added

### 25–26 December · deciding when failure means success

For Finance to HR, the gateway returned [four unreachable replies](../evidence/screenshots/blocked-finance-hr.png). A missing route could produce a similar symptom. The [expected deny entry](../evidence/screenshots/acl-counters.png) recorded four matches, which gave me a reason to attribute this result to the rule. I tested both directions because a new request from HR enters the router through a different subinterface and meets a different access list. Five sampled clients gave me [20 directed tests](verification.md#isolation-between-users).

The [file server](ftp.md) taught me to look at where a failure happened. Finance logged in, downloaded the file and could read the text. When I tried to upload a different file, the server refused the write. Later, the temporary IoT PC timed out before it even saw an FTP login prompt. Both attempts failed, but only the first showed an account permission decision.

### 27 December · proving the backup carried traffic

On 22 December I had corrected a [Finance VLAN mismatch](troubleshooting.md#a-finance-port-in-the-wrong-vlan). The gateway replied, and I still had a gap in the evidence. The working primary link could have carried every reply.

Five days later I interrupted that primary link. Spanning tree moved the forwarding path from Fa0/4 to Fa0/5. Once the alternative settled, the client received four replies from its gateway and four from the web host. Restoring the link moved the root port back to Fa0/4. That sequence showed [how Finance recovered](troubleshooting.md#following-the-backup-path). It left the duration of the interruption and the fate of an existing session unmeasured.

Wireless surprised me too. The trunk allowed VLAN 50, yet the second distribution switch reached the root through Admin. After a diagnostic restart the [direct path returned](troubleshooting.md#wireless-took-a-detour). I can explain how I identified the detour and verified recovery. The original cause is still unknown.

### 27–29 December · breaking and restoring the IoT portal

The [pre-migration documentation](https://github.com/Oxigen76/price-cut-network-security-lab/tree/docs/security-evidence) shows the servers and IoT devices sharing a subnet. The [current design](design.md#address-plan) places the servers in VLAN 60 and the devices in VLAN 70.

Moving the devices onto their own VLAN gave me a place to filter their traffic. The portal worked before I applied my first access list. With the list active, the page loaded but the door, window and camera disappeared. Removing the filter brought them back.

The deny counter told me the router was dropping traffic. The [camera packet](../evidence/screenshots/iot-camera-packet.png) showed the missing detail. The camera opened a separate TCP connection to port 31000 on the registration server. I added permission for that destination and service, then reapplied the filter.

I checked the result from both sides. The temporary IoT client still timed out when connecting to FTP on the same host. From Admin, I could [see the camera image](iot-segmentation.md#5-check-the-camera-from-admin), change the window in the topology and operate the door. I restored the initial device states afterwards.

Next time I would record the normal device connections before designing the filter. I would also keep a working copy ready for rollback and choose a visible action, such as opening the window, as part of the acceptance test.

## What I would report after the retest

On 29 December the [wireless client received 32 replies from 32 requests](verification.md#connectivity-by-segment). That result belongs alongside the earlier lost reply. Finance also lost the first request to two hosts before both repeats succeeded. I kept the initial attempts in the record because the later successes cannot explain them.

A successful download tells me that the server can reply to Finance. It leaves open whether the server can start a new connection to that PC. I would [test from the servers first](security-review.md#proposed-server-vlan-tests), introduce one filter and repeat the same checks. Keeping the [Finance pilot](security-review.md#proposed-finance-pilot) separate would make it easier to identify which change affected a service.

[Explore the commands behind these decisions](commands.md)

## What the project adds to my portfolio

| Skill | A decision I can explain | Evidence |
|---|---|---|
| Network design | Why the server switch carries two VLANs on one router trunk | [Address plan](design.md#address-plan) |
| Security validation | How to relate a denied request to the intended source and destination | [Directional tests](verification.md#isolation-between-users) |
| Risk assessment | Why isolated departments are still exposed to a compromised shared device | [Security review](security-review.md) |
| Troubleshooting | Why an allowed VLAN can still take an unexpected path | [Wireless path analysis](troubleshooting.md#wireless-took-a-detour) |
| Operational documentation | How to separate configured, observed and reported behaviour | [Device records](../configs/README.md) and [recovery register](../evidence/recovery.csv) |

## What remains in the current lab

| Priority | Next check | Evidence that would close it |
|---|---|---|
| 1 | [Test connections from servers](security-review.md#proposed-server-vlan-tests), pilot a VLAN 60 inbound filter and retest | Compare results before and after filtering, check rule counters and repeat the shared service checks. |
| 2 | Pilot the [proposed Finance policy](security-review.md#proposed-finance-pilot) | Compare results with the [service baseline](verification.md#service-checks-on-29-december), observe FTP data traffic and check device registration. |
| 3 | Repeat the full isolation matrix after policy changes | Record the 20 directed client tests alongside matching router counters. |
| 4 | Confirm saved-file persistence | Identify the exact saved copy, reopen it and compare against the eight matched exports. Review the old topology label. |
| 5 | Investigate intermittent loss if it recurs | Record initial and repeated probes with simulator events for the same time window. |
| 6 | Review service settings | Verify logging and time synchronisation claims with an event and a timestamp. |
| 7 | Reconcile the [assignment requirements](requirements.md) with the model | Account for all workstation ports and document a simulated external path with explicit policy tests if internet access is included. |

## From a classroom model to a physical proposal

Sales illustrates the difference between address capacity and socket capacity. Its /26 provides 62 usable addresses. The scenario calls for 52 PCs and a printer, which fit alongside a gateway. The simulated switch has only 24 FastEthernet ports and currently uses two of them for uplinks. A physical design needs a second access switch or a different layout.

The separate planning exercise considered a 48-port and a 24-port switch for Sales, optics at both ends of each fibre link, rack power and backup storage. A hardware subtotal would omit server specifications, subscriptions, installation and recurring costs. A complete budget would need those inputs and a site survey.

## What I would change in a second version

1. **Narrow server access.** Write down the required services for each segment and test both allowed and denied operations. Give infrastructure management its own policy.
2. **Test a different failure.** The single router and its trunk to DIST-SW1 are the next dependencies to address. Design a second gateway path, then measure interruptions with continuous probes and application checks.
3. **Separate service availability from network availability.** Test what clients experience when a service stops while the host still answers pings. Record how DNS and application recovery differ.

The IoT retest demonstrated selected restrictions from a temporary PC. Server-originated traffic and the full user policy remain open. The sampled clients stayed isolated in the recorded ICMP tests and reached the gateway and web host after individual access-link failures. Whole-device recovery, uninterrupted sessions and full-scale capacity remain open questions.
