# SOC-LINUX-006: Linux SSH Authentication Investigation

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | `SOC-LINUX-006` |
| Incident type | Linux SSH authentication activity |
| Endpoint | `KALI-ENDPOINT` |
| Wazuh agent ID | `002` |
| Log source | SSH daemon authentication logs |
| SIEM | Wazuh 4.14 |
| Detection rules | `5710`, `5712`, `5715` |
| Classification | SSH authentication detections observed; activity requires contextual correlation |
| Investigation status | Evidence reviewed |

## 2. Objective

Review Linux SSH authentication events collected from the Kali endpoint by Wazuh, identify failed authentication activity, and verify whether successful SSH authentication events were also recorded.

## 3. Lab Environment

| Component | Details |
|---|---|
| Linux endpoint | Kali Linux |
| Wazuh agent name | `KALI-ENDPOINT` |
| Wazuh agent ID | `002` |
| SIEM manager | `soc-wazuh-server` |
| SIEM version | Wazuh 4.14 |
| Authentication service | OpenSSH (`sshd`) |

## 4. Failed SSH Authentication Activity

Wazuh recorded repeated SSH login attempts using a non-existent user on December 3, 2026.

The dashboard evidence includes the following detections:

| Wazuh rule ID | Alert level | Rule description |
|---|---:|---|
| `5710` | 5 | `sshd: Attempt to login using a non-existent user` |
| `5712` | 10 | `sshd: brute force trying to get access to the system. Non existent user.` |

One screenshot filtered for failed-password events displays five matching events between approximately `16:53:23` and `16:53:35` on December 3, 2026. Another screenshot filtered for Rule `5710` displays nine matching events in its selected time range.

The Rule `5712` alert is evidence that Wazuh's SSH brute-force detection logic matched the observed sequence. It does not, by itself, establish that an account was compromised.

## 5. Successful SSH Authentication

A separate Wazuh event records successful SSH authentication on December 4, 2026.

| Field | Observed value |
|---|---|
| Timestamp | `2026-12-04 15:34:07.706` |
| Endpoint | `KALI-ENDPOINT` |
| Agent ID | `002` |
| Rule ID | `5715` |
| Alert level | 3 |
| Description | `sshd: authentication success.` |

The screenshot confirms one successful SSH authentication event. The available screenshot does not establish that this successful login used the same account or originated from the same source as the failed attempts recorded on December 3.

## 6. Investigation and Analysis

1. Wazuh received SSH authentication events from the Kali endpoint.
2. Multiple failed attempts involving a non-existent username were visible in the dashboard.
3. Rule `5710` generated level 5 detections for attempts using a non-existent user.
4. Rule `5712` generated a level 10 brute-force detection for the observed sequence.
5. A separate successful SSH authentication was recorded on December 4 under Rule `5715`, level 3.
6. The available evidence does not correlate the successful authentication with the earlier failed attempts by username, source IP, or session.

Repeated SSH failures can indicate password guessing or automated scanning. A successful authentication event should be reviewed separately and correlated with the account, source address, session, and surrounding system activity before determining whether access was unauthorized.

## 7. Incident Classification

**Detection outcome:** Successful. Wazuh recorded repeated failed SSH authentication attempts and generated the corresponding SSH detection alerts. A separate successful SSH authentication event was also recorded.

**Analyst assessment:** Suspicious authentication activity was detected, but compromise is not established by the available evidence.

The successful login is not attributed to the earlier failed attempts because the screenshots do not show sufficient account and source-IP correlation.

## 8. Recommended SOC Analyst Actions

1. Review the full SSH authentication records, including usernames, source IP addresses, timestamps, and authentication outcomes.
2. Determine whether the failed attempts originated from one source or multiple sources.
3. Check whether the successful login used the same account and source address as any preceding failed attempts.
4. Review the account's authorization and expected login activity.
5. Correlate SSH activity with Linux process, privilege-escalation, and network events.
6. Escalate to the appropriate incident-response tier if unauthorized access or suspicious post-login activity is identified.

## 9. Conclusion

The Linux endpoint successfully forwarded SSH authentication telemetry to Wazuh. The investigation confirmed repeated failed attempts using a non-existent username, a level 10 brute-force detection under Rule `5712`, and a separate successful SSH authentication under Rule `5715`.

The evidence demonstrates working Linux SSH log monitoring and detection in the SOC lab. It does not establish that the successful login was related to the earlier failed attempts or that the endpoint was compromised.

## 10. Evidence

The following screenshots support the findings in this report:

- `screenshots/linux-ssh/Screenshot 2026-12-03 170033.png` — failed-password events and Rule `5712` brute-force detection.
- `screenshots/linux-ssh/Screenshot 2026-12-03 170002.png` — repeated Rule `5710` non-existent-user detections.
- `screenshots/linux-ssh/Screenshot 2026-12-04 154418.png` — successful SSH authentication under Rule `5715`.
