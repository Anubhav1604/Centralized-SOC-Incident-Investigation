# Centralized SOC and Incident Investigation Lab

A hands-on Security Operations Center (SOC) lab built to practice centralized log collection, security monitoring, alert triage, and incident investigation using Wazuh, Sysmon, Windows Firewall logs, and Suricata.

The project brings together Windows and Linux endpoint telemetry with network security events and documents six evidence-based investigations.

## Project Objectives

- Centralize Windows and Linux endpoint logs in Wazuh.
- Collect Windows process and network telemetry using Sysmon.
- Monitor Windows Firewall events.
- Integrate Suricata IDS alerts into Wazuh.
- Investigate authentication failures, encoded PowerShell execution, network scans, and IDS alerts.
- Analyze a synthetic phishing email and its HTML attachment.
- Document findings, alert classifications, evidence, and recommended SOC analyst actions.

## Lab Architecture

```mermaid
flowchart TB
    subgraph Endpoints["Lab endpoints"]
        WIN["Windows 10 endpoint<br/>WIN-AS-10<br/>Wazuh agent 001"]
        KALI["Kali Linux endpoint<br/>KALI-ENDPOINT<br/>Wazuh agent 002"]
    end

    subgraph Telemetry["Telemetry sources"]
        SYSMON["Sysmon<br/>Process and network events"]
        FIREWALL["Windows Firewall<br/>pfirewall.log"]
        SSH["Linux SSH authentication logs"]
        SURICATA["Suricata IDS<br/>EVE JSON"]
    end

    WIN --> SYSMON
    WIN --> FIREWALL
    KALI --> SSH
    KALI --> SURICATA

    SYSMON --> WAZUH["Wazuh manager<br/>Ubuntu Server 24.04.5<br/>Wazuh 4.14"]
    FIREWALL --> WAZUH
    SSH --> WAZUH
    SURICATA --> WAZUH

    WAZUH --> DASH["Wazuh Dashboard<br/>Alert review and investigation"]
```

## Lab Environment

| Component | Details |
|---|---|
| SIEM platform | Wazuh 4.14, all-in-one deployment |
| SIEM server | Ubuntu Server 24.04.5 LTS |
| Windows endpoint | Windows 10, `WIN-AS-10` |
| Windows Wazuh agent | `WIN10-ENDPOINT`, agent ID `001` |
| Linux endpoint | Kali Linux |
| Linux Wazuh agent | `KALI-ENDPOINT`, agent ID `002` |
| Windows telemetry | Sysmon 15.22.0 and Windows Firewall logging |
| Network IDS | Suricata 8.0.8 |
| IDS event format | EVE JSON |
| Dashboard | Wazuh Dashboard |

### Lab network

| System | Lab IP address |
|---|---|
| Wazuh manager | `192.168.11.153` |
| Windows endpoint | `192.168.11.159` |
| Kali Linux endpoint | `192.168.11.128` |

These are private lab network addresses.

## Tools and Technologies

- **Wazuh:** Centralized endpoint monitoring, event collection, alerting, and investigation.
- **Sysmon:** Windows process creation, network connection, and file creation telemetry.
- **Windows Security auditing:** Authentication failure events, including Event ID `4625`.
- **Windows Defender Firewall logging:** Records allowed and blocked network traffic.
- **Suricata:** Network IDS event generation and EVE JSON logging.
- **Nmap:** Authorized network scanning during firewall testing.
- **Linux SSH logs:** Authentication activity monitoring on the Kali endpoint.
- **MITRE ATT&CK:** Technique mapping used in relevant detections.

## Detection and Investigation Coverage

| Investigation | Main telemetry / detection | Outcome |
|---|---|---|
| Phishing email analysis | Synthetic email headers, URL and HTML attachment inspection | Phishing-like characteristics documented; sample is synthetic |
| Windows failed logins | Windows Security Event ID `4625`; Wazuh rules `60122` and `60204` | Repeated failed logins detected in controlled testing |
| Network scan and firewall | Nmap scan and Windows Firewall DROP events; Wazuh rule `4101` | Blocked traffic observed; custom rule `100510` validated in `wazuh-logtest` |
| Suricata IDS | Suricata EVE JSON forwarded to Wazuh; rule `86601` | IDS events collected centrally and reviewed |
| Encoded PowerShell | Sysmon Event ID `1`; Wazuh rule `92057`; MITRE `T1059.001` | Controlled encoded-command execution detected |
| Linux SSH authentication | Wazuh rules `5710`, `5712`, and `5715` | Failed attempts and a separate successful login observed |

## Incident Reports

Detailed investigation reports are available in [`incident-reports/`](incident-reports/).

| Report | Description |
|---|---|
| [SOC-PHISH-001](incident-reports/SOC-PHISH-001.md) | Synthetic phishing email and attachment analysis |
| [SOC-WIN-002](incident-reports/SOC-WIN-002.md) | Windows failed logon investigation |
| [SOC-NET-003](incident-reports/SOC-NET-003.md) | Network scan and Windows Firewall investigation |
| [SOC-IDS-004](incident-reports/SOC-IDS-004.md) | Suricata IDS alert monitoring and Wazuh integration |
| [SOC-PS-005](incident-reports/SOC-PS-005.md) | Encoded PowerShell execution detection |
| [SOC-LINUX-006](incident-reports/SOC-LINUX-006.md) | Linux SSH authentication investigation |

## Key Investigation Findings

### Windows authentication failures

A controlled test generated Windows Security Event ID `4625`. Wazuh recorded individual failed-logon detections under Rule `60122` and a multiple-failures detection under Rule `60204`. The activity was generated intentionally for lab validation.

### Encoded PowerShell

A harmless PowerShell command was Base64-encoded and executed using `-EncodedCommand`. Sysmon recorded process creation as Event ID `1`, and Wazuh generated Rule `92057` at level `12`, mapped to MITRE ATT&CK `T1059.001`. The command printed the marker `SOC-LAB-ENCODED-TEST`.

### Network scan and firewall

An authorized Nmap scan was performed from Kali against the Windows lab endpoint. Windows Firewall logging recorded DROP events from the Kali endpoint, and Wazuh collected firewall events under Rule `4101`. The custom frequency-based rule `100510` was then validated in `wazuh-logtest` using a real archived Windows Firewall log line. It matched after the configured repeated-event condition was met. A live end-to-end alert from the running manager was not verified.

### Suricata integration

Suricata EVE JSON events were collected by the Kali Wazuh agent and forwarded to the Wazuh manager. The dashboard showed 13 Suricata events under Rule `86601`. Reviewed signatures included informational or protocol-flow alerts; these were not treated as proof of malicious activity.

### Linux SSH authentication

Wazuh recorded repeated SSH attempts involving a non-existent username, including Rule `5710` and a Rule `5712` brute-force detection. A separate successful SSH authentication was recorded under Rule `5715`. The available evidence does not establish that the successful login was related to the earlier failures.

### Phishing analysis

The phishing exercise used synthetic `.test` and `.example` domains and a documentation-only TEST-NET-3 IP address. The email included simulated SPF and DMARC failures, no DKIM signature, urgency, a verification URL, and an HTML attachment requesting credentials. These indicators were analyzed as training artifacts, not real-world malicious infrastructure.

## Repository Structure

The repository separates incident reports, evidence screenshots, configuration documentation, and the custom detection rule.

```text
Centralized-SOC-Incident-Investigation/
├── README.md
├── incident-reports/
│   ├── SOC-PHISH-001.md
│   ├── SOC-WIN-002.md
│   ├── SOC-NET-003.md
│   ├── SOC-IDS-004.md
│   ├── SOC-PS-005.md
│   └── SOC-LINUX-006.md
├── configurations/
│   ├── wazuh/
│   │   ├── wazuh-manager-settings.md
│   │   ├── wazuh-windows-agent-settings.md
│   │   └── wazuh-kali-agent-settings.md
│   └── suricata/
│       └── suricata-configuration-settings.md
├── detection-rules/
│   └── windows-firewall/
│       └── wazuh-local-rules.md
└── screenshots/
    ├── 00-project-setup/
    ├── 01-windows-telemetry/
    ├── 02-linux-ssh-investigation/
    ├── 03-powershell-detection/
    ├── 04-windows-failed-logins/
    ├── 05-windows-firewall-port-scan/
    ├── 06-suricata-ids/
    ├── linux-ssh/
    ├── network-scan/
    ├── suricata-ids/
    └── windows-login/
```

Configuration files in this repository are explanatory documentation of reviewed settings, not complete, ready-to-deploy configuration files. Sensitive credentials and enrollment keys are not included.

## Project Limitations and Notes

- This is a controlled learning lab. Authentication tests, PowerShell execution, and network scans were authorized simulations.
- Alert severity indicates the configured detection level; it does not independently prove compromise.
- The Linux successful SSH event is separate from the earlier failed attempts in the available evidence. No relationship between them is asserted.
- The Windows Firewall custom correlation rule `100510` matched in `wazuh-logtest` using repeated copies of a real archived firewall log. A live end-to-end alert in the running manager or dashboard was not verified.
- The phishing email uses reserved example domains and a documentation-only IP address. These should not be treated as live malicious indicators.
- The Suricata events reviewed in this lab include informational and protocol-flow detections. An IDS alert requires analyst context and does not automatically indicate an incident.
- No production environment or third-party system was targeted.

## Skills Practiced

- SIEM deployment and endpoint onboarding
- Windows and Linux log collection
- Windows event and Sysmon analysis
- Authentication monitoring and alert triage
- PowerShell process investigation
- Network traffic and firewall log analysis
- IDS event ingestion and review
- Phishing email and attachment analysis
- MITRE ATT&CK mapping
- Incident documentation and evidence-based classification

## Disclaimer

This repository documents an educational SOC lab built for defensive security learning. All tests were performed in an authorized lab environment. The findings describe the evidence collected during those exercises and should not be interpreted as claims of compromise in a production environment.
