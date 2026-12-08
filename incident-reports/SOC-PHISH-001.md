# SOC-PHISH-001: Phishing Email Analysis

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | `SOC-PHISH-001` |
| Incident type | Phishing email analysis |
| Analysis type | Synthetic training email |
| Sender | `security-alert@example-suspicious.test` |
| Recipient | `employee@company.example` |
| Subject | Urgent! Your account will be suspended |
| Sample date | 07 December 2026 |
| Attachment | `Account_Verification.html` |
| Classification | Phishing-like characteristics in a synthetic training sample |

## 2. Objective

Analyze a synthetic phishing email by examining its headers, URL and
HTML attachment. Identify suspicious characteristics, record relevant
indicators, and document the investigation findings.

## 3. Email Sample

| Field | Sample value |
|---|---|
| From | `IT Support <security-alert@example-suspicious.test>` |
| To | `employee@company.example` |
| Subject | `Urgent! Your account will be suspended` |
| Date | 07 December 2026 |
| Message | Account suspension within 24 hours unless the recipient verified their identity |
| URL | `https://login-example.test/verify` |
| Attachment | `Account_Verification.html` |

The message uses urgency and the threat of account suspension to
encourage the recipient to act quickly.

## 4. Email Header Analysis

The synthetic email contained these headers:

``` text
From: IT Support <security-alert@example-suspicious.test>
To: employee@company.example
Subject: Urgent! Your account will be suspended
Return-Path: <mailer@example-suspicious.test>
Received: from mail.example-suspicious.test (203.0.113.25) by mail.company.example
Authentication-Results: mail.company.example; spf=fail; dkim=none; dmarc=fail
Message-ID: <12345@example-suspicious.test>
Content-Type: text/html
```

### Findings

| Header / field | Observation | Interpretation |
|---|---|---|
| From | `security-alert@example-suspicious.test` | Synthetic sender domain |
| Return-Path | `mailer@example-suspicious.test` | Same synthetic domain |
| Received | `203.0.113.25` | TEST-NET-3 documentation address |
| SPF | Fail | Simulated SPF authentication failure |
| DKIM | None | No DKIM signature indicated |
| DMARC | Fail | Simulated DMARC authentication failure |
| Content-Type | `text/html` | HTML-formatted email |

SPF, DKIM and DMARC failures can increase suspicion, but do not
independently prove phishing. Forwarding and mail configuration issues
can also affect authentication results.

The address `203.0.113.25` is reserved for documentation and does not
identify a real sending server.

## 5. URL Analysis

URL:

``` text
https://login-example.test/verify
```

| Component | Value | Description |
|---|---|---|
| Scheme | `https` | HTTPS scheme |
| Hostname | `login-example.test` | Synthetic training hostname |
| Path | `/verify` | Account-verification style path |

The request to verify an account under a short deadline is a
social-engineering warning sign. The `.test` hostname is reserved for
testing and is not a live phishing domain.

## 6. Attachment Analysis

**Filename:** `Account_Verification.html`

The attachment was created as a harmless HTML training sample and
inspected as text.

| Field | Value |
|---|---|
| File type | HTML document |
| Content | HTML form requesting username and password |
| Form action | `https://example.com/verify` |
| SHA-256 | `e62a4c030012f4e02698584c4c3e2f7d6120766e10a2dbcb7650d6573882076f` |

The HTML contained username and password fields. Its form action
referenced `https://example.com/verify`.

This demonstrates a credential-harvesting style of page. The sample was
created for analysis; no credentials were submitted and no credential
collection was established.

## 7. Indicators

| Indicator | Value | Assessment |
|---|---|---|
| Sender domain | `example-suspicious.test` | Synthetic training domain |
| URL hostname | `login-example.test` | Synthetic training hostname |
| Source IP | `203.0.113.25` | TEST-NET-3 documentation address |
| Attachment | `Account_Verification.html` | Training HTML file |
| Attachment SHA-256 | `e62a4c030012f4e02698584c4c3e2f7d6120766e10a2dbcb7650d6573882076f` | Hash of the training file |

A VirusTotal lookup of `example.com` returned 0 detections out of 90 at
the time checked. This was a benign control lookup only; it does not
establish the reputation of the synthetic `.test` indicators or the
attachment.

## 8. Investigation and Analysis

The investigation identified the following phishing-like
characteristics:

1.  The subject used urgent language and threatened account suspension.
2.  The message requested identity verification.
3.  The simulated SPF and DMARC results failed, and no DKIM signature
    was indicated.
4.  The URL path and message context suggested account verification.
5.  The HTML attachment contained username and password fields.

These characteristics are consistent with common phishing techniques
that attempt to create urgency and persuade recipients to disclose
credentials.

However, this was a synthetic training sample. The reserved domains and
documentation IP do not represent verified malicious infrastructure.

## 9. Incident Classification

**Analyst assessment:** Phishing-like characteristics identified in a
synthetic training sample.

**Real-world threat verdict:** Not established.

The sample demonstrates suspicious email characteristics and a
credential-requesting HTML page. However, the reserved example domains
and documentation IP do not establish a real phishing campaign,
malicious sender, live credential-harvesting site or victim compromise.

## 10. Recommended SOC Analyst Actions

If similar activity is reported in a production environment:

1.  Preserve the original email, including full headers.
2.  Inspect the sender, Return-Path, Received chain and authentication
    results.
3.  Extract URLs and domains without opening suspicious links directly.
4.  Analyze attachments in an isolated, controlled environment.
5.  Calculate and record file hashes.
6.  Enrich genuine indicators using approved threat-intelligence
    sources.
7.  Search email and endpoint telemetry for other recipients or related
    activity.
8.  If a user interacted with the email, investigate browser, endpoint
    and authentication logs.
9.  Escalate confirmed or unresolved suspicious activity according to
    the organization's incident-response process.
10. Follow approved procedures for message removal, blocking and
    credential resets when justified by evidence.

## 11. Conclusion

This exercise demonstrated a structured phishing-analysis workflow
covering email headers, authentication results, URL components,
attachment inspection, hashing and indicator handling.

The synthetic email contained phishing-like characteristics, including
urgency, a request for identity verification, failed simulated
email-authentication results and an HTML form requesting credentials.

Because the sample used reserved example domains and a
documentation-range IP address, the analysis does not establish a real
malicious sender, live phishing infrastructure or compromise.

## 12. Evidence

The attachment analysis documented the HTML file type, credential-requesting form fields, form action, and SHA-256 hash recorded in Section 6. The sample was inspected as text; no credentials were submitted and no credential collection was established.