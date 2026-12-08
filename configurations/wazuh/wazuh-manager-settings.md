# Wazuh Manager Configuration Notes

## Environment

- Platform: Ubuntu Server 24.04.5 LTS
- SIEM: Wazuh 4.14
- Configuration file: `/var/ossec/etc/ossec.conf`

## Verified global settings

The following settings were observed in the manager configuration:

| Setting | Configured value | Purpose |
|---|---|---|
| `jsonout_output` | `yes` | Enables JSON output for alerts |
| `alerts_log` | `yes` | Writes alerts to the alert log |
| `logall` | `no` | Disables the plain-text archive of all events |
| `logall_json` | `yes` | Enables JSON archival of received events |
| `email_notification` | `no` | Disables email notifications |
| `agents_disconnection_time` | `15m` | Agent disconnection threshold |
| `update_check` | `yes` | Enables update checks |
| `log_alert_level` | `3` | Minimum alert level written to the alert log |
| `email_alert_level` | `12` | Email alert threshold; email notifications are disabled |

The configured SMTP server and sender/recipient values are example placeholders in the supplied configuration and are not active email settings while email notifications remain disabled.

## Secure agent communication

The manager's `<remote>` block contains:

```xml
<remote>
  <connection>secure</connection>
  <port>1514</port>
  <protocol>tcp</protocol>
  <queue_size>131072</queue_size>
</remote>
```

This confirms secure agent communication over TCP port `1514`.

## Manager-side log collection

The configuration contains these manager-side log collection entries:

```xml
<ossec_config>
  <localfile>
    <log_format>journald</log_format>
    <location>journald</location>
  </localfile>

  <localfile>
    <log_format>syslog</log_format>
    <location>/var/ossec/logs/active-responses.log</location>
  </localfile>

  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/dpkg.log</location>
  </localfile>
</ossec_config>
```

These entries collect the system journal, Wazuh active-response log, and package-management log.

## Archive and alert storage

- Alerts are written because `alerts_log` is set to `yes`.
- All received events are archived in JSON because `logall_json` is set to `yes`.
- Plain-text archival of all events is disabled because `logall` is set to `no`.

## Scope and verification

This document records only the settings visible in the reviewed portions of `/var/ossec/etc/ossec.conf`. It is documentation of the existing configuration, not a replacement configuration file.

Windows and Kali endpoint-specific log collection settings are configured on their respective agents and are not established by this manager configuration excerpt.
