[Price-Cut](../README.md) / [Verification](verification.md#shared-services) / IoT

# IoT integration and access control

**25–29 December 2026 · Cisco Packet Tracer · Admin PC7**

The Admin workstation used the internal portal at `10.10.10.114` to monitor a simulated door, window and camera. Three checks answered different questions. Did the devices register? Did a control change the simulated device? Could Admin still reach the portal after the router filters were applied?

## From registration to control

On 25 December the [portal listed all three devices](../evidence/screenshots/iot-registered.png). The camera panel was still black. For the window test, each capture includes the portal and the simulated window above it, so both states can be compared directly.

| Window open | Window closed |
|:---:|:---:|
| [![Window open in the topology with the portal control on](../evidence/screenshots/iot-window-open.png)](../evidence/screenshots/iot-window-open.png) | [![Window closed in the topology with the portal control off](../evidence/screenshots/iot-window-closed.png)](../evidence/screenshots/iot-window-closed.png) |

The open and closed states matched the two portal commands. The door panel also showed a change in lock selection. A complete lock and unlock cycle was not captured.

## Camera output

[![Admin portal displaying the simulated camera image with the camera enabled](../evidence/screenshots/iot-camera.png)](../evidence/screenshots/iot-camera.png)

*25 December · Enabling the camera produced a simulated image. Motion detection and automated alerts were outside the test.*

## Access after user filtering

On 26 December, after the inbound access lists were applied, PC7 signed in over HTTP using the server’s private IP address. All three devices appeared with green status indicators.

[![PC7 portal after filtering, listing the door, window and camera](../evidence/screenshots/iot-after-acl.png)](../evidence/screenshots/iot-after-acl.png)

This confirms portal access from Admin. The [router rules](../configs/r-pricecut.cfg) also permit traffic from other user segments towards the portal. The test does not establish exclusive Admin access. A useful follow-up is to define who should be allowed to manage IoT devices and verify the permitted and denied cases separately.

The 26 December check covered the device list. The earlier window and camera tests were separate. On 27 December the [server and IoT migration](iot-segmentation.md) introduced a separate filter for the devices. After a correction, the operator reported that all three were visible and that the window moved and returned.

## Camera check after the correction

On 29 December, the [PC7 capture](../evidence/screenshots/iot-after-filter.png) showed all three registration indicators in green and a visible camera image. The operator confirmed that the door and window responded and the devices returned to their initial states. [Compare the portal before and after the filter](iot-segmentation.md#5-check-the-camera-from-admin).

[Address plan](design.md#address-plan) · [FTP permissions](ftp.md) · [Remaining checks](lessons.md#what-remains-in-the-current-lab)
