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

The custom rule was validated with Wazuh `wazuh-logtest` on 8 December 2026.

The test used a real Windows Firewall `full_log` value copied from a Wazuh archive event. The log decoded with the `windows-firewall` decoder and matched built-in rule `4101`. Repeated submissions in the same `wazuh-logtest` session caused custom rule `100510` to match at level `10`, with the configured frequency of six and timeframe of 60 seconds.

**Verification boundary:** This confirms that the custom rule logic matches in `wazuh-logtest`. A live end-to-end test showing rule `100510` in the running manager's `alerts.json` or Wazuh Dashboard has not been completed. Do not claim that a real network scan generated this custom alert.

## 4. Built-in versus local rules

- Rule `4101` is a Wazuh rule referenced by the custom correlation rule; it is not defined in the supplied `local_rules.xml` excerpt.
- Rule `100510` is a locally defined SOC lab rule.
- Rule `100001` is an example rule present in the default local rules file.

## Scope

This document describes only the contents supplied from `/var/ossec/etc/rules/local_rules.xml` and the previously recorded firewall investigation context. It does not claim that the custom rule has been tested successfully or that it is currently producing alerts.
