[Price-Cut](../README.md) / Project retrospective

# What I learned from Price-Cut

The most useful change in my approach was to decide what evidence would answer a question before running the next test. The lab changed how I read network results.

### A failed ping needs an explanation

The blocked clients did not time out. Their gateway answered with *Destination host unreachable*. A missing route can produce the same message, so the client output alone could not prove that the access list was responsible. I compared it with the router’s deny counter. For Finance to HR, [four unreachable replies](../evidence/screenshots/blocked-finance-hr.png) lined up with four matches on the expected rule. This made it possible to explain why that particular test passed. I also kept a separate check for shared services, since blocking every destination would have defeated the purpose of the network.

### A spare cable is only part of recovery

The Finance access port was in the wrong VLAN on one end. Correcting that mismatch fixed the configuration, but a gateway ping could still travel over the healthy primary link. Following the switch from Fa0/4 to Fa0/5 and back showed how the path changed. That is why the recovery record includes the active port alongside the packet count.

### Reaching a server and using it are separate checks

Finance could read a shared file, yet its [upload failed with a permissions error](ftp.md). The [IoT portal](iot.md) raised a related question. Seeing the window listed established registration. Comparing the portal switch with the window in the topology showed that the control actually worked. For the next version, I would test who can issue each command as well as who can reach the server.

### A portal can load while its devices disappear

The first IoT filter allowed web traffic, yet the device list disappeared. The deny counter gave me a reason to investigate. The [camera packet](iot-segmentation.md) supplied the missing detail. It showed a separate TCP connection to port 31000 on the registration server. I would now record normal device traffic before introducing a new filter, keep a rollback copy and check both the portal and a physical action in the simulation.

### Evidence has a time and a scope

The HR command window contained three successful pairs of pings. It did not show which link was active for the last pair. I kept the original record separate from that later screenshot. The same principle applies to the wireless test that lost one reply. A clean repeat is worth recording alongside the failed attempt.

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
| 1 | Reopen a separate saved copy and compare it with the exports | Fresh interface, route, trunk, STP and ACL records. Verify the closed test port, review the old topology label and capture the camera image after filtering. |
| 2 | Recheck applications before changing user access | DNS, HTTP and HTTPS, Finance–Admin mail, a file transfer with content verification and a fresh portal control check. |
| 3 | Pilot the [proposed Finance policy](security-review.md#proposed-finance-pilot) | Compare permitted and denied operations, observe FTP data traffic, repeat all 20 user directions and confirm registration still works. |
| 4 | Investigate intermittent wireless loss | Log the first and repeated probes, their destinations and timing. Retain failures and avoid attributing them to a cause without evidence. |
| 5 | Review service settings | Check the resolver after reopening and verify any logging or time synchronisation claims with an actual event or timestamp. |
| 6 | Reconcile the [assignment requirements](requirements.md) with the model | Account for all workstation ports and document a simulated external path with explicit policy tests if internet access is included. |

## From a classroom model to a physical proposal

Sales illustrates the difference between address capacity and socket capacity. Its /26 provides 62 usable addresses. The scenario calls for 52 PCs and a printer, which fit alongside a gateway. The simulated switch has only 24 FastEthernet ports and currently uses two of them for uplinks. A physical design needs a second access switch or a different layout.

The separate planning exercise considered a 48-port and a 24-port switch for Sales, optics at both ends of each fibre link, rack power and backup storage. A hardware subtotal would omit server specifications, subscriptions, installation and recurring costs. A complete budget would need those inputs and a site survey.

## What I would change in a second version

1. **Narrow server access.** Write down the required services for each segment and test both allowed and denied operations. Give infrastructure management its own policy.
2. **Test a different failure.** The single router and its trunk to DIST-SW1 are the next dependencies to address. Design a second gateway path, then measure interruptions with continuous probes and application checks.
3. **Separate service availability from network availability.** Test what clients experience when a service stops while the host still answers pings. Record how DNS and application recovery differ.

The IoT retest demonstrated selected restrictions from a temporary PC. Server-originated traffic and the full user policy remain open. The sampled clients stayed isolated in the recorded ICMP tests and reached the gateway and web host after individual access-link failures. Whole-device recovery, uninterrupted sessions and full-scale capacity remain open questions.
