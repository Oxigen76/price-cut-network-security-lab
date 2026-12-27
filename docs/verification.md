[Price-Cut](../README.md) / Verification

# What was tested

The simulation used one representative client per user segment. The tables retain the difference between packet counts visible in an image and results recorded by the operator. Selected captures are included here. The CSV files retain the wider test record.

## Isolation between users

![Each off-diagonal cell is a blocked ICMP direction. Tests within a segment were excluded.](../assets/isolation.svg)

The five clients produced 5 × 4 directed pairs. Each sent four IPv4 echo requests to a client in another segment. Each test recorded zero replies and four matches on its corresponding deny entry. The checks accumulated as the five access lists were introduced on 25–26 December. The complete matrix was not repeated after the last change.

**Example.** The Finance client at `10.10.10.67` attempted to reach HR at `10.10.10.98`. In the [router configuration](../configs/r-pricecut.cfg), the Finance subinterface applies FINANCE_IN on ingress. The HR destination matches its first network deny. The [recorded counters](../evidence/screenshots/acl-counters.png) show four matches at sequence 20. The [test register](../evidence/isolation.csv) links that entry to the client result.

This tests IPv4 ICMP between the sampled endpoints. It leaves other protocols, IPv6, same-segment traffic and other clients outside the measurement.

## Recovery after a link interruption

On 27 December the lab interrupted one access uplink at a time, waited for the alternate port to reach forwarding state, then checked the gateway and web server by IP. The original path was restored before the next cycle. Admin and wireless shared the same switch and had separate test runs.

| Segment | Client | Backup port | Gateway on backup | Web host on backup | After restoration |
|---|---|---|---|---|---|
| Finance | PC0 | Fa0/5 | 4/4 | 4/4 | Reported success |
| HR | PC3 | Fa0/5 | 4/4 | 4/4 | Reported success, see history below |
| Sales | PC4 | Fa0/5 | 4/4 | 4/4 | Reported success |
| Admin | PC7 | Fa0/6 | 4/4 | 4/4 | Reported success |
| Wireless | Tablet PC0 | Fa0/6 | 4/4 | 4/4 | Captured, 4/4 to both |

The [15-phase register](../evidence/recovery.csv) records path cost, active port and probe counts. The primary path cost was 19, the alternate cost was 23 and the restored cost was 19. The probes were taken after stabilisation. No timer or continuous probe measured the interruption itself.

**HR evidence.** The [PC3 history](../evidence/screenshots/hr-pings.png) shows three pairs of successful pings to the gateway and web host. The first two match the initial and backup records. The last pair also shows 4/4 for each destination. The console alone cannot identify the active link at that instant, so the original restored-phase counts remain blank.

**Wireless exception.** One initial web-host test returned three replies out of four. The repeat returned four. The original loss remains unexplained.

## Shared services

| Service | Evidence recorded in the simulation | Last check |
|---|---|---|
| DNS | One client in each segment resolved the internal web name. | 26 Dec |
| Web | Finance loaded the internal page over HTTP and HTTPS by name following the uplink tests. Operator confirmation. | 27 Dec |
| Mail | A new message reached Admin from Finance. The reply appeared in Finance. The simulator clock differed from the capture date. | 27 Dec |
| [FTP](ftp.md) | Admin uploaded a file. Read-only clients downloaded it. A separate Finance upload was refused with a 550 response. Fresh sessions confirmed transfer after the default account was removed. | 26 Dec |
| [IoT](iot.md) | The portal listed the door, camera and window. Earlier captures showed the window opening and closing. | 26 Dec |

The [FTP screenshots](ftp.md) show successful transfers and a refused write. The [IoT screenshots](iot.md) compare device registration, control and portal access after filtering.

The [nine FTP checks](../evidence/file-transfer.csv) include expected denials and visual content checks. The read-only upload denial predates default-account removal. FTP and the IoT portal still need a fresh check following the uplink work. Ping replies from the web host establish IP reachability only.

[Trace the Finance recovery](troubleshooting.md) · [Open work](lessons.md)
