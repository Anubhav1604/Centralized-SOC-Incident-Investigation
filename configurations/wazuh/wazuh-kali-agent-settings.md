# Wazuh Kali Linux Agent Configuration

## Environment

- Endpoint: Kali Linux 2026.3
- Wazuh agent name: `KALI-ENDPOINT`
- Wazuh manager address: `192.168.11.153`
- Agent communication: TCP port `1514`
- Protocol: TCP
- Configuration profile: `kali, kali2026, kali2026.3`
- Agent configuration file: `/var/ossec/etc/ossec.conf`

## 1. Manager connection and enrollment

The Kali agent is configured to connect to the Wazuh manager at `192.168.11.153` using TCP port `1514`.

The configuration enables enrollment, uses AES as the cryptographic method, and enables automatic agent restart.

## 2. Agent event buffer

The client buffer is enabled with:

- Queue size: `5000`
- Configured event rate: `500` events per second

## 3. Suricata EVE JSON collection

The agent has an explicit localfile entry for Suricata:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

This configures Wazuh to read Suricata's EVE JSON log from `/var/log/suricata/eve.json`.

In this lab, Suricata events were separately verified as received by the Wazuh manager. The dashboard showed events in the `suricata` group, including Wazuh rule `86601`.

## 4. Additional log sources

The supplied configuration also contains these local log collection entries:

| Log source | Format |
|---|---|
| `journald` | `journald` |
| `/var/log/nginx/access.log` | `apache` |
| `/var/log/nginx/error.log` | `apache` |
| `/var/log/apache2/error.log` | `apache` |
| `/var/log/apache2/access.log` | `apache` |
| `/var/ossec/logs/active-responses.log` | `syslog` |
| `/var/log/vsftpd.log` | `syslog` |
| `/var/log/dpkg.log` | `syslog` |
| `/var/log/suricata/eve.json` | `json` |

These are configured collection paths. The configuration alone does not establish that every listed file exists or generated events during the lab.

## 5. Rootcheck

Rootcheck is enabled and configured to check:

- Files and potential trojans
- Device files and system checks
- Processes, ports, and network interfaces

The configured scan frequency is `43200` seconds (12 hours). NFS scanning is skipped.

## 6. File Integrity Monitoring (Syscheck)

Syscheck is enabled and configured to scan on agent start, then every `43200` seconds (12 hours).

Configured monitored directories include:

- `/etc`, `/usr/bin`, `/usr/sbin`
- `/bin`, `/sbin`, `/boot`

Several paths and file types are excluded. Sensitive files such as `/etc/shadow` and `/etc/gshadow` are configured with `nodiff`, meaning they can be checked without generating file-content diffs.

The configuration sets a maximum Syscheck output rate of 50 events per second and enables database synchronization every five minutes.

## 7. Security Configuration Assessment (SCA)

SCA is enabled, scans on startup, and is configured to run every `12h`.

## 8. System inventory (Syscollector)

Syscollector is enabled and configured to scan on startup and every hour.

The configured inventory categories include:

- Hardware and operating system
- Network information
- Installed packages
- Ports
- Processes
- Users and groups
- Services
- Browser extensions

## 9. Periodic command collection

The agent runs two configured commands every `360` seconds (six minutes):

- A `netstat` command to collect listening-port information
- `last -n 20` to collect recent login history

These are command-based localfile collection entries.

## 10. Other integrations and response settings

| Component | Observed configuration |
|---|---|
| CIS-CAT | Disabled |
| Osquery | Disabled |
| Active response | Enabled (`disabled=no`) |
| Agent internal logging | Plain format |

Active Response being enabled in the configuration does not, by itself, establish that a response action was executed during an incident.

## 11. Relevance to this SOC lab

The Kali agent configuration supports:

- Forwarding Suricata EVE JSON events to Wazuh
- Collecting system journal and selected service/application logs
- Monitoring important Linux system directories and files
- Running Rootcheck and SCA assessments
- Collecting endpoint inventory
- Periodically collecting listening-port and login-history information

The lab separately verified Suricata event ingestion by Wazuh. This document records the configuration supplied for the Kali agent and does not claim that every configured log path produced events.

## Scope

This document summarizes the supplied contents of `/var/ossec/etc/ossec.conf`. It documents the existing agent configuration and is not intended to replace the configuration file.
