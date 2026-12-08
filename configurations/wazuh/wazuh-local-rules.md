# Wazuh Local Detection Rules

## Environment

- Wazuh manager: Ubuntu Server 24.04.5 LTS
- Configuration file: `/var/ossec/etc/rules/local_rules.xml`

This document records the rules present in the supplied `local_rules.xml` output.

## 1. Example SSH authentication rule

The file contains the following example rule:

```xml
<rule id="100001" level="5">
  <if_sid>5716</if_sid>
  <srcip>1.1.1.1</srcip>
  <description>sshd: authentication failed from IP 1.1.1.1.</description>
  <group>authentication_failed,pci_dss_10.2.4,pci_dss_10.2.5,</group>
</rule>
```

This is part of the example content in the default local rules file. It matches events associated with parent rule `5716` when the source IP is `1.1.1.1`. It is not evidence of an SSH event from that IP in this lab.

## 2. SOC lab Windows Firewall correlation rule

The file also contains this SOC lab rule:

```xml
<rule id="100510" level="10" frequency="6" timeframe="60">
  <if_matched_sid>4101</if_matched_sid>
  <same_source_ip />
  <description>SOC Lab: Repeated Windows Firewall drops from the same source IP.</description>
  <group>firewall_drop,port_scan_detection,local,</group>
</rule>
```

### Rule settings

| Field | Configured value | Meaning |
|---|---|---|
| Rule ID | `100510` | Local rule identifier |
| Level | `10` | Configured alert severity level |
| Parent/matched rule | `4101` | Correlates events matching Wazuh rule 4101 |
| Frequency | `6` | Requires six matching events |
| Timeframe | `60` seconds | Correlation window |
| Source condition | `same_source_ip` | Matching events must share a source IP |
| Groups | `firewall_drop`, `port_scan_detection`, `local` | Rule classification groups |

The rule is configured to detect repeated Windows Firewall drop events from the same source IP, based on events matching rule `4101`.

## 3. Verification status

The presence of rule `100510` in `local_rules.xml` confirms that it is defined in the local rules configuration.

It has **not been verified as successfully triggered** in the lab evidence available for this documentation. Do not describe it as a confirmed detection or claim that it generated an alert unless a corresponding Wazuh alert is captured and reviewed.

The earlier firewall investigation did confirm Windows Firewall DROP events in Wazuh archives. That evidence is separate from proof that this custom correlation rule fired.

## 4. Built-in versus local rules

- Rule `4101` is a Wazuh rule referenced by the custom correlation rule; it is not defined in the supplied `local_rules.xml` excerpt.
- Rule `100510` is a locally defined SOC lab rule.
- Rule `100001` is an example rule present in the default local rules file.

## Scope

This document describes only the contents supplied from `/var/ossec/etc/rules/local_rules.xml` and the previously recorded firewall investigation context. It does not claim that the custom rule has been tested successfully or that it is currently producing alerts.
