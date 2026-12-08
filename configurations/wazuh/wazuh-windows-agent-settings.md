# Wazuh Windows Agent Configuration

## Environment

- Endpoint: `WIN-AS-10`
- Wazuh agent name: `WIN10-ENDPOINT`
- Wazuh agent configuration file: `C:\Program Files (x86)\ossec-agent\ossec.conf`
- Wazuh manager address: `192.168.11.153`
- Agent communication: TCP port `1514`
- Protocol: TCP
- Configuration profile: `windows, windows10`

## 1. Manager connection and enrollment

The Windows agent is configured to connect to the Wazuh manager at `192.168.11.153` over TCP port `1514`.

Relevant settings:

```xml
<client>
  <server>
    <address>192.168.11.153</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
  <config-profile>windows, windows10</config-profile>
  <crypto_method>aes</crypto_method>
  <notify_time>20</notify_time>
  <time-reconnect>60</time-reconnect>
  <auto_restart>yes</auto_restart>
  <enrollment>
    <enabled>yes</enabled>
    <agent_name>WIN10-ENDPOINT</agent_name>
  </enrollment>
</client>
```

The configuration enables enrollment and automatic agent restart. It specifies AES as the cryptographic method.

## 2. Agent event buffer

```xml
<client_buffer>
  <disabled>no</disabled>
  <queue_size>5000</queue_size>
  <events_per_second>500</events_per_second>
</client_buffer>
```

The client buffer is enabled, with a queue size of 5,000 events and a configured processing limit of 500 events per second.

## 3. Windows event log collection

The agent collects events from these Windows Event Log channels:

| Channel | Collection format |
|---|---|
| `Application` | `eventchannel` |
| `Security` | `eventchannel` |
| `System` | `eventchannel` |
| `Microsoft-Windows-Sysmon/Operational` | `eventchannel` |

The Security channel includes an XPath query that excludes the following event IDs from collection:

`5145, 5156, 5447, 4656, 4658, 4663, 4660, 4670, 4690, 4703, 4907, 5152, 5157`

Sysmon Operational events are collected through the Windows Event Channel integration. This supports the lab's process-creation, network-connection, and file-creation investigation work.

## 4. Windows Firewall log collection

The agent is configured to monitor the Windows Firewall text log:

```xml
<localfile>
  <location>C:\Windows\System32\LogFiles\Firewall\pfirewall.log</location>
  <log_format>syslog</log_format>
</localfile>
```

This allows the agent to read firewall log entries for analysis by Wazuh. In this lab, firewall DROP entries from the Kali endpoint were observed in Wazuh archives.

## 5. File Integrity Monitoring (Syscheck)

File Integrity Monitoring is enabled:

- Scan frequency: `43200` seconds (12 hours)
- Monitored locations include selected files under `%WINDIR%`, Windows system directories, the hosts/configuration directory, and the Startup programs directory.
- The Startup programs directory is configured for real-time monitoring.
- Several registry locations under `HKEY_LOCAL_MACHINE` are monitored.
- Explicit file and registry exclusions are configured.

The configuration also sets a Windows audit interval of 60 seconds and a Syscheck maximum output rate of 50 events per second.

## 6. Rootcheck and Security Configuration Assessment

**Rootcheck** is enabled. The agent references the Windows application and malware rootcheck lists.

**Security Configuration Assessment (SCA)** is enabled:

- Scan on agent start: enabled
- Scan interval: `12h`

## 7. System inventory (Syscollector)

Syscollector is enabled and configured to scan on startup and then every hour.

The configured inventory categories include:

- Hardware and operating system
- Network information
- Installed packages
- Listening and other ports (`ports all="yes"`)
- Processes
- Users and groups
- Services
- Browser extensions

## 8. Other integrations and response settings

| Component | Observed configuration |
|---|---|
| CIS-CAT | Disabled |
| Osquery | Disabled |
| Active response | Enabled (`disabled=no`) |
| Agent internal logging | Plain format |

Active response being enabled in the configuration does not, by itself, establish that a response action was executed during an incident.

## 9. Relevance to this SOC lab

The reviewed agent configuration supports collection of:

- Windows Application, Security, and System event channels
- Sysmon Operational events
- Windows Firewall log entries
- File integrity and registry monitoring data
- Endpoint inventory and SCA data

The lab has separately verified Sysmon events and Windows Firewall log entries arriving at the Wazuh manager. Those observations are evidence of event collection; the configuration excerpt alone does not prove that every configured event source generated events during testing.

## Scope

This document summarizes the settings visible in the `ossec.conf` content supplied for the Windows endpoint. It documents the existing configuration and is not intended to replace the agent configuration file.
