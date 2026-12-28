[Price-Cut](../README.md) / Troubleshooting

# Three ways a working link can mislead

For the later application failure, see [why the camera disappeared after IoT filtering](iot-segmentation.md).

## A Finance port in the wrong VLAN

The secondary Finance link connected SW-FINANCE Fa0/5 to DIST-SW2 Gi1/0/1. The distribution end reported access VLAN 1 while the department used VLAN 10. After correction, the port reported Finance and PC0 reached its gateway.

| 22 December | What to look for |
|---|---|
| [Before](../evidence/screenshots/finance-before.png) | The operational access VLAN is 1. |
| [After](../evidence/screenshots/finance-corrected.png) | Gi1/0/1 now shows VLAN 10. The warning visible on Gi1/0/2 concerns the neighbouring HR link. |
| [Client check](../evidence/screenshots/finance-gateway.png) | The gateway returned four replies. This check alone could still have used the primary link. |

To verify the backup itself, the question changed from “Can the client reach its gateway?” to “Which port carried the traffic when it did?”

## Following the backup path

On 27 December the Finance access switch showed Fa0/4 as its root port. The alternative, Fa0/5, was blocked by spanning tree. Interrupting Fa0/4 produced the following sequence.

| Observation | Interpretation |
|---|---|
| [Fa0/5 becomes Root FWD](../evidence/screenshots/finance-alternate.png) | The forwarding path moved to the second distribution switch. Path cost increased from 19 to 23. |
| [Two successful pings](../evidence/screenshots/finance-pings.png) | Four replies from the gateway and four from the web host after the alternate path settled. |
| [Fa0/4 returns to Root FWD](../evidence/screenshots/finance-restored.png) | Cost returned to 19. Fa0/5 returned to Altn BLK. |

The terminal images are from the Finance test sequence. Some captures omit the window title. The final switch state and the operator’s subsequent reachability report are separate observations.

## Wireless took a detour

The [trunk between the distribution switches](../evidence/screenshots/wireless-trunk.png) allowed VLAN 50, but the original spanning-tree output omitted the inter-switch port for that VLAN. DIST-SW2 [reached the root through Admin at a cost of 38](../evidence/screenshots/wireless-detour.png). The permitted VLAN list described the configuration, while the root port revealed the path actually in use.

A diagnostic restart of the inter-switch link in Packet Tracer preceded the [return of VLAN 50 to the direct path](../evidence/screenshots/wireless-direct.png). The resulting state can be checked from three viewpoints.

| Device | VLAN 50 observation |
|---|---|
| [DIST-SW1](../evidence/cli/dist-sw1.txt) | Root bridge. Gi1/0/6 is designated and forwarding. |
| [DIST-SW2](../evidence/cli/dist-sw2.txt) | Gi1/0/5 leads directly to the root at cost 4. |
| [SW-ADMIN](../evidence/cli/sw-admin.txt) | Fa0/4 is forwarding. Fa0/6 is connected but blocked on this end for both VLAN 40 and VLAN 50. |

The sequence documents recovery. The evidence is insufficient to identify why the port was initially absent. A follow-up could compare the same three views immediately after reopening a saved copy and again after spanning tree settles.
