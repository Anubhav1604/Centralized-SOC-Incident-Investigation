# SOC-IDS-004: Suricata IDS Integration and Alert Investigation

## 1. Incident Overview

| Field | Details |
|---|---|
| Project component | Network Intrusion Detection |
| IDS | Suricata 8.0.8 |
| IDS host | Kali Linux |
| IDS interface | `eth0` |
| IDS host IP | `192.168.11.128` |
| Monitored network | `192.168.11.0/24` |
| Rule source | Emerging Threats Open |
| IDS log | `/var/log/suricata/eve.json` |
| SIEM | Wazuh 4.14 |
| Wazuh agent | `KALI-ENDPOINT` |
| Agent ID | `002` |
| Wazuh rule observed | `86601` |
| Wazuh alert level | `3` |
| Classification | Informational / benign lab traffic |

## 2. Objective

Install and configure Suricata as a network intrusion detection system, generate IDS events, and forward Suricata's JSON event log to the central Wazuh manager for monitoring and investigation.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| IDS platform | Kali Linux |
| Kali IP address | `192.168.11.128` |
| Network interface | `eth0` |
| `HOME_NET` | `192.168.11.0/24` |
| SIEM manager | Ubuntu Server |
| Wazuh manager IP | `192.168.11.153` |
| Wazuh agent | `KALI-ENDPOINT` (`002`) |
| Suricata version | `8.0.8` |
| Wazuh version | `4.14` |

## 4. Suricata Installation and Configuration

Suricata 8.0.8 was installed on Kali Linux and configured to monitor the `eth0` network interface.

The network variables were configured as follows:

```yaml
HOME_NET: "[192.168.11.0/24]"
EXTERNAL_NET: "!$HOME_NET"
```

The Emerging Threats Open ruleset was downloaded using `suricata-update`. The ruleset contained approximately 53,670 rules.

Configuration validation was performed using:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

The configuration test completed successfully, with 53,670 rules loaded and zero failed or skipped rules.

The Suricata service was enabled and confirmed active and running. Suricata generated events in EVE JSON format at:

```text
/var/log/suricata/eve.json
```

## 5. Alert Generation and Analysis

Suricata generated alerts during lab network activity. The EVE JSON log recorded alert metadata including timestamps, source and destination addresses, protocol information, signature identifiers, categories, severity, and action.

### Alert 1: Possible Kali Linux Hostname in DHCP Request

| Field | Value |
|---|---|
| Signature | `ET INFO Possible Kali Linux hostname in DHCP Request Packet` |
| SID | `2022973` |
| Category | Potential Corporate Privacy Violation |
| Severity | `1` |
| Source IP | `192.168.11.128` |
| Destination IP | `192.168.11.254` |
| Destination port | `67` |
| Action | `allowed` |

**Analysis:** The alert identified a DHCP request containing a Kali Linux hostname. This was expected lab-related network behavior and did not indicate compromise.

### Alert 2: GNU/Linux APT User-Agent

| Field | Value |
|---|---|
| Signature | `ET INFO GNU/Linux APT User-Agent Outbound likely related to package management` |
| SID | `2013504` |
| Category | Not Suspicious Traffic |
| Severity | `3` |
| Destination IP | `91.189.91.82` |
| Destination host | `in.archive.ubuntu.com` |
| Destination port | `80` |
| User-Agent | `Debian APT-HTTP/1.3` |

**Analysis:** The alert identified outbound HTTP traffic associated with the APT package manager. The observed user-agent and destination were consistent with package-management activity.

### Additional observed signature: Suricata stream event

The EVE JSON screenshot also records SID `2210038`, `SURICATA STREAM FIN out of window`, with category `Generic Protocol Command Decode`, severity `3`, and action `allowed`. This confirms that Suricata recorded a TCP stream-related signature. The available event details alone do not establish malicious activity, so it is treated as an observed IDS event rather than a confirmed incident.

The reviewed DHCP and APT alerts were consistent with expected lab or package-management traffic.

## 6. Wazuh Integration

The Suricata EVE JSON log was added to the Kali Wazuh agent configuration:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

The Wazuh agent was restarted and confirmed active.

The Wazuh manager received Suricata events from agent `KALI-ENDPOINT` (ID `002`). The events were decoded and identified with:

| Field | Observed value |
|---|---|
| Wazuh rule ID | `86601` |
| Rule level | `3` |
| Rule groups | `ids`, `suricata` |
| Agent | `KALI-ENDPOINT` |
| Agent ID | `002` |

The Wazuh dashboard displayed 13 events when filtered using the Suricata rule group. The manager archive also contained the decoded event and the original Suricata JSON data.

## 7. Investigation and Analysis

The investigation verified the IDS-to-SIEM event pipeline:

1. Suricata was installed and configured on Kali Linux.
2. The Emerging Threats Open ruleset was downloaded and loaded successfully.
3. Suricata generated EVE JSON events during network activity.
4. The Kali Wazuh agent monitored `/var/log/suricata/eve.json`.
5. The Wazuh manager received and decoded Suricata events.
6. The Wazuh dashboard displayed events associated with the `suricata` rule group.
7. The manager archive retained the event data, including the original JSON payload.

The DHCP and APT signatures were consistent with expected lab and package-management activity. The additional TCP stream signature was recorded, but the available evidence was insufficient to attribute it to malicious activity.

## 8. Incident Classification

**Detection result:** Suricata generated IDS events and Wazuh successfully collected and displayed them.

**Analyst verdict:** Informational / benign lab activity for the reviewed DHCP and APT events. The additional TCP stream event remains an observed IDS signature without evidence establishing compromise.

No evidence of endpoint compromise was identified from the reviewed events.

## 9. Recommended SOC Analyst Actions

When investigating Suricata alerts in a production environment:

1. Review the alert signature, SID, category, and severity.
2. Identify source and destination IP addresses, ports, and protocols.
3. Inspect the related EVE JSON event and packet metadata.
4. Determine whether the traffic is expected for the affected host and application.
5. Correlate IDS events with firewall, endpoint, and SIEM telemetry.
6. Enrich relevant external IPs, domains, and file hashes using approved threat-intelligence sources.
7. Escalate suspicious or unexplained activity for further investigation.
8. Document the analyst verdict and supporting evidence.

## 10. Conclusion

Suricata was successfully installed and configured on Kali Linux to monitor the lab network. The Emerging Threats Open ruleset loaded successfully, and Suricata generated EVE JSON events.

The Kali Wazuh agent forwarded the events to the central Wazuh manager, where they were decoded, retained in the manager archive, and displayed in the dashboard under the Suricata rule group.

This exercise verified centralized collection and visibility of IDS events. The reviewed DHCP and APT alerts were consistent with benign lab and package-management traffic. An additional TCP stream signature was observed and retained for contextual investigation.

## 11. Evidence

The screenshots below document the Suricata service state, raw EVE JSON alert data, Wazuh dashboard events, and manager-side archive record.

| Screenshot | Evidence |
|---|---|
| `screenshots/suricata-ids/01-suricata-service-status.webp` | Suricata service shown as enabled and active (running). |
| `screenshots/suricata-ids/02-suricata-eve-alert-details.webp` | Raw EVE JSON alert details, including SID `2210038`, signature, category, severity, and network flow fields. |
| `screenshots/suricata-ids/03-wazuh-suricata-dashboard.webp` | Wazuh Events view filtered to rule `86601` for agent `KALI-ENDPOINT` (ID `002`), showing 13 hits. |
| `screenshots/suricata-ids/04-wazuh-manager-archive-event.webp` | Wazuh manager archive record showing rule `86601`, groups `ids` and `suricata`, agent metadata, and the original event payload. |
| `screenshots/suricata-ids/05-wazuh-suricata-13-events.png` | Earlier Wazuh dashboard view of 13 Suricata events from the Kali endpoint. |
