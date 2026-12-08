# SOC-NET-003: Network Port Scan and Windows Firewall Investigation

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | `SOC-NET-003` |
| Incident type | Network port scan / firewall drop events |
| Source endpoint | Kali Linux |
| Source IP | `192.168.11.128` |
| Destination endpoint | `WIN-AS-10` (Windows 10) |
| Destination IP | `192.168.11.159` |
| Log source | Windows Defender Firewall |
| Log file | `C:\\Windows\\System32\\LogFiles\\Firewall\\pfirewall.log` |
| Wazuh agent | `WIN10-ENDPOINT` |
| Agent ID | `001` |
| Wazuh rule observed | `4101` |
| Wazuh rule level | `5` |
| Classification | True positive detection — benign authorized lab activity |
| Status | Investigated and closed |

## 2. Objective

The objective was to perform an authorized network port-scan simulation
against the Windows 10 lab endpoint, enable Windows Firewall logging,
and verify whether firewall drop events could be collected centrally by
Wazuh.

A port scan can help an analyst identify which network services are
exposed. When performed without authorization, it may be part of
reconnaissance. In this exercise, the scan was performed only against
the user's own isolated lab endpoint.

## 3. Lab Environment

-   Kali Linux scanner: `192.168.11.128`
-   Windows 10 target: `WIN-AS-10`
-   Windows target IP: `192.168.11.159`
-   Wazuh manager: `192.168.11.153`
-   Windows Wazuh agent: `WIN10-ENDPOINT` (ID: 001)
-   Wazuh version: 4.14

## 4. Test Execution

### Initial Port Scan

The following Nmap command was executed from Kali Linux:

``` bash
nmap -sS -T3 -p 21,22,80,135,139,443,445,3389 192.168.11.159
```

The scan checked a selected set of TCP ports on the Windows endpoint.

Before enabling Windows Firewall, the scan reported:

-   Ports 135, 139, 445 and 3389 as open.
-   Ports 21, 22, 80 and 443 as closed.

### Windows Firewall Configuration

Windows Firewall profiles were enabled on the Windows endpoint:

``` powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True
```

Blocked-connection logging was enabled:

``` powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -LogBlocked True
```

The firewall log was written to:

``` text
C:\Windows\System32\LogFiles\Firewall\pfirewall.log
```

A subsequent Nmap scan showed several selected ports as filtered, while
port 3389 remained open.

## 5. Evidence Collection

### Windows Firewall Log

The firewall log contained inbound TCP SYN traffic from Kali
(`192.168.11.128`) to Windows (`192.168.11.159`).

The relevant entries recorded the action as `DROP`, including traffic
directed to destination ports 135, 139 and 445.

Two scan-related bursts were observed:

| Approximate time | Source IP | Destination IP | Observed action |
|---|---|---|---|
| `15:38:18–15:38:19` | `192.168.11.128` | `192.168.11.159` | `DROP` |
| `15:55:34–15:55:35` | `192.168.11.128` | `192.168.11.159` | `DROP` |

These entries support that Windows Firewall logged blocked inbound
connection attempts during the lab scan.

### Wazuh Log Collection

The Windows firewall log was configured for collection by the Wazuh
agent using this `localfile` entry:

``` xml
<localfile>
  <location>C:\Windows\System32\LogFiles\Firewall\pfirewall.log</location>
  <log_format>syslog</log_format>
</localfile>
```

After restarting the Windows Wazuh service, the agent began monitoring
the firewall log.

The Wazuh manager's archives contained the firewall events from agent
`WIN10-ENDPOINT` (ID 001).

The observed decoded event included:

-   Rule ID: `4101`
-   Rule level: `5`
-   Decoder: `windows-firewall`
-   Action: `DROP`
-   Protocol: TCP
-   Source IP: `192.168.11.128`
-   Destination IP: `192.168.11.159`
-   Log location: `pfirewall.log`

## 6. Wazuh Detection Analysis

The manager successfully received and decoded the Windows Firewall DROP
events.

The standard Wazuh rule 4101 was observed in the manager's archive data.
However, the individual rule 4101 events did not appear as ordinary
alerts in the `wazuh-alerts-*` dashboard search.

The reason identified during configuration review was that the standard
rule definition includes the `no_log` option. This suppresses individual
alert logging for that rule while allowing the event to be used by
correlation logic.

A custom local correlation rule was drafted during the lab, but it was
not confirmed as validated and active. Therefore, this report does not
claim that the custom rule generated an alert.

## 7. Investigation and Analysis

The investigation established:

1.  Nmap was used from Kali Linux to scan selected TCP ports on the
    Windows lab endpoint.
2.  Windows Firewall was enabled and configured to log blocked
    connections.
3.  The firewall log recorded dropped inbound TCP traffic from
    `192.168.11.128` to `192.168.11.159`.
4.  The Windows Wazuh agent collected the firewall log.
5.  The Wazuh manager received and decoded the events as Windows
    Firewall DROP events under rule 4101.
6.  Individual rule 4101 events were not shown as ordinary dashboard
    alerts because the standard rule uses `no_log`.

The source and destination addresses, timing and dropped traffic were
consistent with the authorized Nmap activity performed in this lab.

## 8. Incident Classification

**Detection verdict:** True Positive.

The firewall correctly recorded blocked traffic associated with the
port-scan test, and Wazuh successfully collected and decoded those
records.

**Security verdict:** Benign authorized lab activity.

The scan was intentionally performed by the lab owner against their own
Windows endpoint. The evidence does not indicate an unauthorized
external attacker or a successful compromise.

## 9. Severity Assessment

The observed Wazuh rule 4101 had level 5. This is the rule's configured
level for a firewall drop event.

The level should not be interpreted as proof of compromise. The activity
was closed as benign after confirming that it matched the authorized lab
test.

## 10. Recommended SOC Analyst Actions

If similar activity is observed in a production environment:

1.  Identify the source and destination IP addresses.
2.  Review the number, timing and distribution of connection attempts.
3.  Identify the destination ports and protocols involved.
4.  Determine whether the source system is authorized to perform
    scanning.
5.  Correlate firewall events with IDS, endpoint and network telemetry.
6.  Check whether any services accepted connections during or after the
    scan.
7.  Escalate unexplained or repeated scanning activity to L2.
8.  Follow approved network containment and investigation procedures if
    malicious reconnaissance is suspected.

## 11. Conclusion

This investigation demonstrated how a network port-scan simulation can
be observed through Windows Firewall logging and centralized Wazuh
collection.

The Windows endpoint recorded dropped inbound TCP traffic from the Kali
scanner. The Windows Wazuh agent forwarded the firewall log, and the
manager decoded the events under rule 4101.

The test verified firewall log collection and central visibility. It did
not establish a successful compromise. The activity was classified as
benign because it was an authorized lab exercise.

## 12. Evidence

**Screenshot:** `screenshots/network-scan/01-windows-firewall-drop-events.png`

The Wazuh dashboard screenshot documents Windows Firewall DROP events collected from `WIN10-ENDPOINT` (agent ID `001`). The observed events correspond to traffic from Kali (`192.168.11.128`) to the Windows endpoint (`192.168.11.159`).

The manager archive is the supporting evidence that rule `4101` events were received and decoded. The absence of individual rule `4101` entries in the ordinary alerts view is consistent with the standard rule's `no_log` configuration.

The custom correlation rule was drafted but not validated as active. No custom correlation alert is claimed in this report.
