# SOC-WIN-002: Windows Failed Login and Brute-Force Detection

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | SOC-WIN-002 |
| Incident Type | Multiple Failed Login Attempts |
| Endpoint | WIN-AS-10 |
| Endpoint IP | 192.168.11.159 |
| Username | Hacker |
| Log Source | Windows Security Event Log |
| Windows Event ID | 4625 |
| Wazuh Agent | WIN10-ENDPOINT |
| Agent ID | 001 |
| Wazuh Rule IDs | 60122, 60204 |
| MITRE ATT&CK | T1110 -- Brute Force |
| Classification | True Positive Detection -- Benign Lab Activity |
| Status | Investigated and Closed |

## 2. Objective

The objective was to simulate multiple failed Windows login attempts and
verify whether Windows Security auditing and Wazuh could detect and
alert on suspicious authentication activity.

Repeated failed logins can indicate password guessing or brute-force
attempts. SOC analysts investigate these events to determine whether
they are accidental failures or potentially malicious activity.

## 3. Lab Environment

-   Windows 10 endpoint: `WIN-AS-10`
-   Windows endpoint IP: `192.168.11.159`
-   Wazuh manager IP: `192.168.11.153`
-   Wazuh agent: `WIN10-ENDPOINT` (ID: 001)
-   Monitoring platform: Wazuh 4.14

## 4. Test Execution

A controlled failed-login simulation was performed on the Windows
endpoint using an intentionally incorrect password.

The following command was executed in PowerShell:

```powershell
1..5 | ForEach-Object {
    net use \\127.0.0.1\IPC$ /user:WIN-AS-10\Hacker WrongPassword123
}
```

This generated five failed authentication attempts against the local
Windows endpoint.

The test was performed in the lab using an account and password under
our control.

## 5. Evidence Collection

### Windows Security Event ID 4625

Windows generated Security Event ID 4625, which records a failed logon
attempt.

One observed event contained these details:

| Field | Observed Value |
  ------------------------ ----------------------------------
| Event ID | 4625 |
| Account Name | Hacker |
| Account Domain | WIN-AS-10 |
| Logon Type | 2 -- Interactive |
| Failure Reason | Unknown username or bad password |
| Status | `0xC000006D` |
| SubStatus | `0xC000006A` |
| Source Network Address | `127.0.0.1` |
| Process Name | `svchost.exe` |

**Important interpretation:**

-   `0xC000006D` indicates a logon failure.
-   `0xC000006A` indicates that the password was incorrect.
-   Logon Type 2 represents an interactive logon.
-   The source address `127.0.0.1` is the local loopback address.

### Multiple Failed Login Attempts

Five controlled failed login attempts were generated between
approximately 17:42:46 and 17:42:55 on December 4, 2026.

The events were visible in the Windows Security logs and were forwarded
to the central Wazuh manager.

## 6. Wazuh Detection

Wazuh successfully detected the failed authentication activity.

The following rules were observed:

| Rule ID | Rule Description                    Alert Level |
  --------- --------------------------------- -------------
  | `60122` | Logon Failure | 5 |
  | `60204` | Multiple Windows Logon Failures | 10 |

Rule 60122 identified individual failed logon events.

Rule 60204 detected multiple Windows logon failures and generated a
higher-level alert.

The detection was associated with MITRE ATT&CK technique **T1110 --
Brute Force**.

## 7. Investigation and Analysis

The investigation confirmed:

1.  Windows generated Security Event ID 4625 for failed authentication.
2.  The affected account was `Hacker` on endpoint `WIN-AS-10`.
3.  The observed failure status and substatus indicated an incorrect
    password.
4.  Five controlled failed attempts were generated in the lab.
5.  The Wazuh agent forwarded the events to the manager.
6.  Wazuh generated Rule 60122 and Rule 60204 alerts.

The repeated failures matched the behavior monitored by the brute-force
detection rule.

However, repeated failed logins alone do not prove that an attacker has
compromised an account.

## 8. Incident Classification

**Detection verdict:** True Positive.

Wazuh correctly identified the failed authentication events and detected
the repeated failures.

**Security verdict:** Benign authorized lab activity.

The attempts were intentionally generated as part of the SOC lab
exercise. There was no evidence from this test of unauthorized account
access or successful compromise.

## 9. Severity Assessment

The highest observed Wazuh alert level was 10 under Rule 60204.

This indicates a higher-priority detection than an individual
failed-login alert. It does not independently confirm a successful
attack.

The activity was closed as benign after verifying the controlled test
conditions.

## 10. Recommended SOC Analyst Actions

If similar alerts occur in a production environment:

1.  Identify the affected username and endpoint.
2.  Review the number and frequency of failed login attempts.
3.  Examine source IP addresses and authentication logon types.
4.  Check whether a successful login occurred after the failures.
5.  Correlate the activity with other Windows Security events.
6.  Check whether the account is privileged or belongs to a critical
    system.
7.  Escalate repeated suspicious activity to L2.
8.  Follow approved account-protection and containment procedures if
    malicious activity is confirmed.

## 11. Conclusion

This investigation demonstrated how Windows Security Event ID 4625 and
Wazuh can be used to monitor failed authentication activity.

Five controlled failed login attempts were generated. Wazuh detected the
individual failures using Rule 60122 and identified repeated failures
using Rule 60204.

The test confirmed that the Windows-to-Wazuh monitoring pipeline was
working and that repeated authentication failures could be detected
centrally.

The activity was classified as benign because it was an authorized lab
simulation.

## 12. Evidence

**Screenshot:** `screenshots/windows-login/01-wazuh-multiple-logon-failures.png`

The Wazuh Threat Hunting screenshot shows events from `WIN10-ENDPOINT` (agent ID `001`), including individual failed-login detections under Rule `60122` at level `5` and a multiple Windows logon failures detection under Rule `60204` at level `10`. The displayed events fall between approximately 17:42:47 and 17:42:56 on December 4, 2026.

The dashboard screenshot supports the central collection and repeated-failure detection findings. The detailed Event ID 4625 fields documented in Section 5 are based on the Windows Security event evidence and are not all visible in this dashboard screenshot.
