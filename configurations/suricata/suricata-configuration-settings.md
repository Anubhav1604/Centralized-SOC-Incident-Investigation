# Suricata IDS Configuration

## Environment

- Platform: Kali Linux 2026.3
- Suricata version observed in the lab: 8.0.8
- Configuration file: `/etc/suricata/suricata.yaml`
- Network monitored in configuration: `192.168.11.0/24`
- Capture interface observed in the lab: `eth0`
- EVE JSON log: `/var/log/suricata/eve.json`

## 1. Network variables

The configuration sets:

```yaml
HOME_NET: "[192.168.11.0/24]"
EXTERNAL_NET: "!$HOME_NET"
```

`HOME_NET` identifies the local lab subnet. `EXTERNAL_NET` is defined as traffic outside `HOME_NET`.

The configuration also maps protocol-specific server/client variables such as HTTP, SMTP, SQL, DNS, and other service roles to these network variables.

## 2. Logging

The supplied configuration output confirms that both `fast.log` and `eve.json` logging are enabled.

The EVE JSON output is configured with:

```yaml
- eve-log:
    enabled: yes
    filename: eve.json
```

The full EVE output settings and event-type list were not included in the supplied command output, so this document does not infer which individual EVE event types are enabled.

The lab separately verified that Suricata writes events to `/var/log/suricata/eve.json` and that the Wazuh Kali agent is configured to collect this file as JSON.

## 3. Rule directory and rule file

The exact rule configuration shown in `/etc/suricata/suricata.yaml` is:

```yaml
default-rule-path: /var/lib/suricata/rules

rule-files:
  - suricata.rules
```

Suricata therefore uses `/var/lib/suricata/rules` as its default rule directory and loads `suricata.rules` from that directory.

The configuration also references:

- Classification file: `/etc/suricata/classification.config`
- Reference configuration: `/etc/suricata/reference.config`
- Threshold configuration: `/etc/suricata/threshold.config` (commented out in the supplied configuration)

Separately verified during the lab: Emerging Threats Open rules were fetched and Suricata loaded 53,670 rules with zero failed or skipped rules.

## 4. Network interface

The configuration search output contains interface entries for `eth0` and other interfaces in different sections of the YAML file. The lab's Suricata service and capture setup were separately verified on `eth0`.

This document does not assume that every `interface:` match in the YAML file belongs to the active packet-capture configuration.

## 5. Wazuh integration

The Kali Wazuh agent configuration includes:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

This configures Wazuh to read Suricata's EVE JSON output. The lab separately verified Suricata events arriving in Wazuh, including events in the `suricata` group under rule `86601`.

## 6. Validation and observed lab activity

The lab previously verified:

- Suricata service active on Kali.
- Suricata configuration test completed successfully using `suricata -T`.
- Emerging Threats Open rules loaded: 53,670.
- EVE JSON events generated and collected by the Wazuh agent.
- Suricata-related events visible in the Wazuh dashboard.

Observed alerts were reviewed as benign/informational lab traffic; an IDS alert should not automatically be treated as proof of compromise.

## Scope

This document records settings supported by the supplied configuration output and previously verified lab observations. It does not replace `/etc/suricata/suricata.yaml`.
