# SOC-PS-005: PowerShell Encoded Command Detection

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | SOC-PS-005 |
| Incident Type | Suspicious PowerShell Activity |
| Endpoint | WIN-AS-10 |
| Agent Name | WIN10-ENDPOINT |
| Agent ID | 001 |
| Endpoint IP | 192.168.11.159 |
| Detection Source | Sysmon + Wazuh |
| Sysmon Event ID | 1 – Process Creation |
| Wazuh Rule ID | 92057 |
| Wazuh Alert Level | 12 |
| MITRE ATT&CK | T1059.001 – PowerShell |
| Classification | True Positive Detection – Benign Lab Activity |
| Status | Investigated and Closed |

## 2. Objective

The objective was to simulate PowerShell encoded-command execution in a controlled Windows lab environment and verify whether Sysmon and Wazuh could collect and detect the activity.

Encoded PowerShell commands can hide command content from casual inspection. Attackers may use this technique to make malicious commands less readable.

## 3. Lab Environment

- Windows 10 endpoint: `WIN-AS-10`
- Windows IP: `192.168.11.159`
- Wazuh manager: `192.168.11.153`
- Wazuh agent: `WIN10-ENDPOINT` (ID: 001)
- Sysmon: Version 15.22.0.0
- Wazuh: Version 4.14

## 4. Test Execution

A harmless PowerShell command was created to print a test message.

```powershell
$command = "Write-Output 'SOC-LAB-ENCODED-TEST'"
$encoded = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($command))
powershell.exe -NoProfile -EncodedCommand $encoded
```

**Expected output:**

```text
SOC-LAB-ENCODED-TEST
```

The command was executed successfully. It did not download files, modify system security settings, or perform malicious actions.

## 5. Evidence Collection

### Sysmon Process Creation Event

Sysmon Event ID 1 recorded the PowerShell process creation.

Observed details:

| Field | Observed Value |
|---|---|
| Event ID | 1 |
| Timestamp | 2026-12-08 11:29:52.794 UTC |
| Process ID | 408 |
| Image | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` |
| User | `WIN-AS-10\Hacker` |
| Command Line | `-NoProfile -EncodedCommand ...` |
| Parent Process | `powershell.exe` |
| Parent Process ID | 2064 |

The command line contained a Base64-encoded PowerShell command.

### Wazuh Detection

The event was successfully forwarded from the Windows endpoint to the central Wazuh manager.

Wazuh generated the following alert:

| Field | Observed Value |
|---|---|
| Rule ID | 92057 |
| Rule Level | 12 |
| Description | Powershell.exe spawned a powershell process which executed a base64 encoded command |
| MITRE Technique | T1059.001 |
| Agent | WIN10-ENDPOINT |
| Agent ID | 001 |

**SHA-256 observed in the event:**

```text
9785001B0DCF755EDDB8AF294A373C0B87B2498660F724E76C4D53F9C217C7A3
```

## 6. Investigation and Analysis

The investigation confirmed the following:

1. Sysmon successfully recorded the PowerShell process creation.
2. The command line contained the `-EncodedCommand` parameter.
3. The Windows Wazuh agent forwarded the event to the central manager.
4. Wazuh generated Rule 92057 with alert level 12.
5. The decoded command was a harmless `Write-Output` statement.
6. The command printed `SOC-LAB-ENCODED-TEST`.

The detection was successful. However, encoded PowerShell execution alone does not prove malicious activity. It requires investigation of the command content, parent process, user, execution context and related events.

## 7. Incident Classification

**Detection verdict:** True Positive.

The detection correctly identified encoded PowerShell execution.

**Security verdict:** Benign authorized lab activity.

The command was intentionally executed for testing and only printed a harmless message. No evidence of compromise was identified from this test.

## 8. Severity Assessment

Wazuh generated an alert with level 12. This is the alert's configured severity level, not proof that the endpoint was compromised.

For this controlled test, the activity was classified as benign after investigation.

## 9. Recommended SOC Analyst Actions

If similar activity appears on a production endpoint:

1. Review the complete PowerShell command line.
2. Decode and safely inspect the encoded command.
3. Identify the user and endpoint that executed it.
4. Examine the parent process and surrounding process activity.
5. Check for related network connections, file creation and additional alerts.
6. Correlate the event with other endpoint and network logs.
7. Escalate to L2 if the command is suspicious or its purpose cannot be established.
8. Follow the organization's approved containment procedure if malicious activity is confirmed.

## 10. Conclusion

This investigation successfully demonstrated centralized detection of encoded PowerShell execution.

Sysmon captured the process creation event, the Windows Wazuh agent forwarded it, and the Wazuh manager generated Rule 92057 with alert level 12.

The test confirmed that the SOC monitoring pipeline could identify this behavior. The activity was classified as benign because it was an authorized lab simulation that executed a harmless command.

## 11. Evidence Screenshots

Add the following screenshots to the report repository after verifying that each image exists:

- `screenshots/powershell-detection/01-encoded-command-execution.png` – PowerShell test execution and output.
- `screenshots/powershell-detection/02-sysmon-event.png` – Sysmon Event ID 1 showing the encoded command.
- `screenshots/powershell-detection/03-wazuh-alert.png` – Wazuh Rule 92057 alert.
- `screenshots/powershell-detection/04-wazuh-event-details.png` – Full event details, including command line and process information.
