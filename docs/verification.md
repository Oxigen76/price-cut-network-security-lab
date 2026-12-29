[Price-Cut](../README.md) / Verification

# What was tested

The original isolation tests used one representative client per user segment. A separate temporary PC provided the later IoT probes. The tables retain the difference between packet counts visible in an image and results recorded by the operator. Selected captures are included here. The CSV files retain the wider test record.

## Service checks on 29 December

The [eight configuration snapshots](../configs/README.md) matched the new exports. The [router](../evidence/cli/r-pricecut-2026-12-29.txt) showed seven connected networks. The [server switch](../evidence/cli/sw-servers-2026-12-29.txt) forwarded VLANs 60 and 70 on the trunk and kept the temporary test port disabled.

| Check | Observed result | Evidence |
|---|---|---|
| Addressing and DNS | One client per user segment showed the expected subnet, gateway and DNS settings. All five resolved `price-cut.co.uk` to `10.10.10.117` via `10.10.10.116`. | Client output |
| Web | The internal page responded over both HTTP and HTTPS from Finance. Certificate validation was outside the test. | Operator report |
| Email | Admin received the Finance message. Finance received the reply. | Operator report |
| [FTP](ftp.md#transfer-after-migration) | Admin uploaded 25 bytes. Finance downloaded the same file and confirmed the text matched. The server refused a separate write with code 550. | Client output and visual comparison |
| [IoT](iot-segmentation.md#5-check-the-camera-from-admin) | PC7 displayed three registered devices and the camera image. The operator confirmed door and window operation and restored the initial states. | [Portal capture](../evidence/screenshots/iot-after-filter.png) and operator report |

[Service register](../evidence/service-checks.csv) · [All 23 ping series](../evidence/client-checks.csv)

### Connectivity by segment

Counts show replies received out of requests sent. Each client tested its gateway, the DNS server and the web host. Admin and Wireless also tested the shared FTP and IoT host. A dash means the destination was outside that sample.

| Segment | Client IPv4 | Gateway | DNS host | Web host | FTP and IoT host |
|---|---|---|---|---|---|
| Finance | 10.10.10.67 | 4/4 | 3/4 then 4/4 | 3/4 then 4/4 | — |
| HR | 10.10.10.100 | 4/4 | 4/4 | 4/4 | — |
| Sales | 10.10.10.2 | 4/4 | 4/4 | 4/4 | — |
| Admin | 10.10.10.83 | 4/4 | 4/4 | 4/4 | 4/4 |
| Wireless | 192.168.221.3 | 12/12 | 4/4 | 12/12 | 4/4 |

Finance lost the first request to each of two hosts. Both repeats returned all four replies. Wireless received all 32 replies across eight series. The earlier wireless loss did not recur. The available timings do not establish a cause for either observation.

These results describe the running simulation. They do not identify which saved copy was opened. The isolation matrix and uplink tests below come from earlier sessions.

## Server and IoT migration

**27–28 December** · [Why the camera disappeared from the portal](iot-segmentation.md) covers the first failed policy, the corrected rule and the retest.

| Record | Scope | Result |
|---|---|---|
| I01–I05 | VLANs and pre-filter portal | Both gateways came up. Three devices received leases and the portal displayed an image. |
| I06–I08 | Registration | The first policy disrupted registration. After the TCP 31000 exception, the operator reported three devices and a working window control. |
| I09–I13 | Test PC in VLAN 70 | DHCP, two sets of four ping replies and DNS resolution. The first lookup showed a timeout before the answer. |
| I14–I20 | Restricted destinations | Six ping targets returned no replies. The gateway reported each as unreachable. FTP timed out before login. |
| I21–I23 | Counters, cleanup and save | Aggregate counters were captured and the temporary port was shut down. The operator reported saving the project. |

The [register](../evidence/server-iot.csv) includes observations and operator reports as well as tests. The earlier user matrix and recovery checks below predate this migration.

## Isolation between users

![Each off-diagonal cell is a blocked ICMP direction. Tests within a segment were excluded.](../assets/isolation.svg)

The five clients produced 5 × 4 directed pairs. Each sent four IPv4 echo requests to a client in another segment. None of the destinations replied. The source gateway returned *Destination host unreachable* four times, and the corresponding deny entry recorded four matches. The checks accumulated as the five access lists were introduced on 25–26 December. The full matrix has not been repeated since the uplink changes or IoT migration.

| Source | Client | Client output |
|---|---|---|
| Finance | PC0 | [To HR](../evidence/screenshots/blocked-finance-hr.png) · [To Sales, Admin and Wireless](../evidence/screenshots/blocked-finance-others.png) |
| HR | PC3 | [To Finance](../evidence/screenshots/blocked-hr-finance.png) · [To Sales, Admin and Wireless](../evidence/screenshots/blocked-hr-others.png) |
| Sales | PC4 | [To Finance and HR](../evidence/screenshots/blocked-sales-finance-hr.png) · [To Admin and Wireless](../evidence/screenshots/blocked-sales-others.png) |
| Admin | PC7 | [To Finance, HR and Sales](../evidence/screenshots/blocked-admin-departments.png) · [To Wireless](../evidence/screenshots/blocked-admin-wireless.png) |
| Wireless | Tablet PC0 | [To all four departments](../evidence/screenshots/blocked-wireless-departments.png) |

Some captures omit the window title. In those, the gateway address in each reply identifies the source segment, and the client name comes from the test session. Three captures were cropped to end after the blocked attempts.

**Example.** The Finance client at `10.10.10.67` attempted to reach HR at `10.10.10.98`. In the [router configuration](../configs/r-pricecut.cfg), the Finance subinterface applies FINANCE_IN on ingress. The HR destination matches its first network deny. The [recorded counters](../evidence/screenshots/acl-counters.png) show four matches at sequence 20. The [test register](../evidence/isolation.csv) links that entry to the client result.

This tests IPv4 ICMP between the sampled endpoints. It leaves other protocols, IPv6, same-segment traffic and other clients outside the measurement. It also does not cover traffic that starts from the server subnet, which [has no access list](security-review.md#the-most-important-gap). PC0 and PC7 had different DHCP addresses during the later recovery tests.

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

These results predate migration. See the [29 December checks](#service-checks-on-29-december) for the later session.

| Service | User application evidence before the server and IoT migration | Date |
|---|---|---|
| DNS | One client in each segment resolved the internal web name. | 26 Dec |
| Web | Finance loaded the internal page over HTTP and HTTPS by name following the uplink tests. Operator confirmation. | 27 Dec |
| Mail | A new message reached Admin from Finance. The reply appeared in Finance. The simulator clock differed from the capture date. | 27 Dec |
| [FTP](ftp.md) | Admin uploaded a file. Read-only clients downloaded it. A separate Finance upload was refused with a 550 response. Fresh sessions confirmed transfer after the default account was removed. | 26 Dec |
| [IoT](iot.md) | The portal listed the door, camera and window. Earlier captures showed the window opening and closing. | 26 Dec |

The [FTP screenshots](ftp.md) show successful transfers and a refused write. The [IoT screenshots](iot.md) compare device registration, control and portal access after filtering.

The [nine original FTP checks](../evidence/file-transfer.csv) include a refused write before default-account removal. The [29 December transfer](ftp.md#transfer-after-migration) confirmed the same restriction after migration.

[Trace the Finance recovery](troubleshooting.md) · [Open work](lessons.md)
