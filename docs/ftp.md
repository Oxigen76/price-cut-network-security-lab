[Price-Cut](../README.md) / [Verification](verification.md#shared-services) / FTP

# FTP file sharing and access control

**26 and 29 December 2026 · Cisco Packet Tracer**

Admin needed to publish a file that other departments could read. The access lists allowed clients to reach the shared server at `10.10.10.114`. The FTP service then decided which operations each account could perform. The clearest test came from Finance, where the same account could download a file but could not upload one.

## Can a reader write to the server?

Finance first downloaded `ftp-test.txt` and opened it in the editor. The client then used the reader account to upload a separate 51-byte file. The login succeeded and the server returned **550 Permission denied** for the upload. That sequence distinguishes a permissions decision from a connection failure.

[![Finance logs in and receives FTP 550 when attempting to upload the test file](../evidence/screenshots/ftp-write-denied.png)](../evidence/screenshots/ftp-write-denied.png)

*F03 · Finance, PC0. The separate local file kept the original demonstration file intact.*

## How the file reached the departments

| Role | Granted permissions | Observed behaviour |
|---|---|---|
| Publisher · Admin | Read, write, list | Uploaded a 146-byte text file. |
| Reader · Finance, HR, Sales and staff wireless | Read, list | Downloaded the file on four clients. Finance also attempted a write. |

[Admin upload](../evidence/screenshots/ftp-admin-upload.png) → [Finance directory listing and download](../evidence/screenshots/ftp-finance-download.png) → [File opened on PC0](../evidence/screenshots/ftp-finance-content.png)

The simulator reported the same file size at both ends. The downloaded text was checked visually. Delete and rename were outside the test scope.

### FTP account permissions

**University lab · Cisco Packet Tracer**

The two passwords visible below are common examples used only for fictional accounts in this simulation. The screenshot shows how the publisher and reader permissions differ. [Always hide real passwords before sharing a screenshot.](security-review.md#a-note-on-passwords)

[![Packet Tracer FTP permissions showing write access for the publisher and read and list access for the reader](../evidence/screenshots/ftp-accounts.png)](../evidence/screenshots/ftp-accounts.png)

## What changed after removing the default account?

A [fresh session rejected the removed account](../evidence/screenshots/ftp-default-rejected.png) at the username stage. Two more sessions confirmed that the dedicated accounts could still perform their intended tasks.

| F08 · Finance downloaded the file | F09 · Admin uploaded the file |
|:---:|:---:|
| [![Reader download completed, 146 bytes](../evidence/screenshots/ftp-download-retest.png)](../evidence/screenshots/ftp-download-retest.png) | [![Publisher upload completed, 146 bytes](../evidence/screenshots/ftp-upload-retest.png)](../evidence/screenshots/ftp-upload-retest.png) |

**26 December evidence.** The rejected write was recorded before the default account was removed. The two successful transfers above followed that removal. All three observations predate the 27 December uplink changes. The cropped terminal views use the device assignments in the test register.

**Later network test** · On 28 December a temporary PC in VLAN 70 [timed out before the login prompt](../evidence/screenshots/iot-ftp-timeout.png). That connection tested network access from IoT. [Compare the two outcomes](iot-segmentation.md).

## Transfer after migration

On 29 December, Admin uploaded `test29.txt` to the shared server. The server listed **25 bytes**. Finance used the read-only account to download the file in passive mode. The local directory total rose from 223 to 248 bytes, and the operator confirmed that the text matched the Admin copy.

In a new session, the same read-only account logged in successfully (230). Finance tried to upload a separate local file, `finance-upload-test.txt`. The server returned **550 Permission denied**. This distinguishes a file permission decision from the earlier connection timeout on VLAN 70.

[29 December service register](../evidence/service-checks.csv) · [Nine checks from 26 December](../evidence/file-transfer.csv) · [IoT integration and access control](iot.md) · [Remaining checks](lessons.md#what-remains-in-the-current-lab)
