# LAB-002 – SSH Authentication Failure Investigation

## 1. Investigation Overview

| Field | Details |
|---|---|
| Investigation ID | LAB-002 |
| Investigation Type | Authentication Monitoring |
| Environment | Isolated SOC Home Lab |
| SIEM | Wazuh 5.0.0 |
| Operating System | Amazon Linux 2023 |
| Target Host | wazuh |
| Target IP | 192.168.56.101 |
| Source IP | 192.168.56.1 |
| User Account | wazuh-user |
| MITRE ATT&CK | T1110 – Brute Force |
| Alert Severity | Low (failed authentication) |
| Classification | Benign True Positive |
| Status | Closed – Authorized Lab Activity |

## 2. Objective

The objective of this investigation was to analyze failed
and successful authentication events using Wazuh SIEM.

The investigation focused on:

- Identifying failed authentication attempts.
- Identifying the targeted user account.
- Determining the source of SSH connections.
- Correlating failed and successful authentication events.
- Comparing system-auth and auditd telemetry.
- Distinguishing legitimate user activity from potential
  brute force activity.

## 3. Scenario

Controlled authentication attempts were performed against
the Wazuh virtual machine in an isolated home lab.

Incorrect passwords were intentionally submitted to generate
authentication failure events.

Successful authentication was also tested to examine how
Wazuh records legitimate user access.

Both local console and remote SSH authentication were
examined during the lab.

## 4. Initial Alert Review

The Wazuh Threat Hunting module was used to identify
authentication-related findings.

The investigation started by filtering events associated
with the wazuh-user account.

DQL query:

    user.name: "wazuh-user" and event.category: "authentication"

### Evidence

![Authentication Findings](../evidence/lab-002/01-authentication-findings.png)

## 5. Failed SSH Authentication Analysis

A failed SSH authentication event was examined to identify
the affected account, the source IP address and the
authentication outcome.

| Field | Observed Value |
|---|---|
| event.action | authentication-failure |
| event.outcome | failure |
| event.reason | Failed password |
| user.name | wazuh-user |
| source.ip | 192.168.56.1 |
| process.name | sshd-session |
| wazuh.rule.level | low |

The source IP address belonged to the Windows host
connected to the virtual machine through the VirtualBox
host-only network.

### Evidence

![Failed SSH Authentication](../evidence/lab-002/02-failed-ssh-authentication.png)

## 6. MITRE ATT&CK Mapping

Wazuh associated the failed authentication activity
with the following MITRE ATT&CK classification:

| Category | Value |
|---|---|
| Tactic | Credential Access |
| Tactic ID | TA0006 |
| Technique | Brute Force |
| Technique ID | T1110 |

This classification identifies a potentially relevant
attack technique.

However, a failed authentication event alone is not
sufficient evidence of a brute force attack.

### Evidence

![MITRE ATT&CK Classification](../evidence/lab-002/03-mitre-attack-classification.png)

## 7. Successful SSH Authentication

Successful authentication events were reviewed to identify
legitimate access and compare their attributes with
failed authentication events.

Key attributes included:

- User account.
- Source IP address.
- Source port.
- Authentication outcome.
- Event timestamp.
- Original SSH log message.

### Evidence

![Successful SSH Authentication](../evidence/lab-002/04-successful-ssh-authentication.png)

## 8. Event Correlation

Authentication findings were correlated using:

- Username
- Source IP address
- Event timestamp
- Authentication outcome
- Integration name
- Process information

DQL query:

    user.name: "wazuh-user" and source.ip: "192.168.56.1" and wazuh.integration.name: "system-auth" and event.category: "authentication"

Multiple failed authentication attempts followed by a
successful login can indicate possible credential guessing,
but can also result from legitimate password entry errors.

Additional context is required before classifying such
activity as malicious.

### Evidence

![Authentication Event Correlation](../evidence/lab-002/05-authentication-event-correlation.png)

## 9. Original Linux Log Analysis

The original Linux authentication logs were reviewed
to validate the events displayed in Wazuh.

Command:

    sudo journalctl --since "15 minutes ago" | grep -E "Failed password|Accepted password"

Comparing SIEM findings with original system logs provides
additional context and helps verify the reported activity.

### Evidence

![Linux Authentication Logs](../evidence/lab-002/06-linux-authentication-logs.png)

## 10. Comparison of system-auth and auditd

During the investigation, multiple findings were observed
for a limited number of authentication attempts.

The findings originated from different telemetry sources:

| Integration | Purpose |
|---|---|
| system-auth | Authentication and session-related system logs |
| auditd | Linux security auditing and recorded system events |

A single authentication attempt can generate multiple log
records and findings.

Therefore, the number of findings should not automatically
be interpreted as the number of unique login attempts.

Local console authentication was also examined.

Unlike remote SSH authentication, local console events
may not contain a source IP address.

Correlation across telemetry sources is necessary to
avoid incorrect event counting.

## 11. Investigation Findings

The reviewed authentication failures were generated
intentionally by the lab operator.

The investigation identified:

- The targeted user account.
- The source of remote SSH authentication.
- Failed and successful authentication outcomes.
- The relevant MITRE ATT&CK classification.
- Multiple records generated by different telemetry sources.

No evidence of malicious activity was identified within
the reviewed controlled lab events.

## 12. Incident Classification

| Category | Assessment |
|---|---|
| Detection Validity | True Positive |
| Activity Type | Authorized Lab Activity |
| Final Classification | Benign True Positive |
| Confirmed Compromise | No evidence identified |
| Escalation Required | No |
| Immediate Response | Not required |

The detection correctly identified authentication failures.

However, the underlying activity was legitimate and
intentionally generated in the home lab.

The activity was therefore classified as a Benign True
Positive rather than a confirmed security incident.

## 13. Recommended Production Response

If similar activity were observed in a production
environment, the following checks would be appropriate:

1. Verify the source IP address and associated asset.
2. Identify the affected user account.
3. Review the user's normal authentication behavior.
4. Determine the frequency of failed attempts.
5. Check whether a successful login followed the failures.
6. Review account privileges.
7. Investigate post-authentication activity.
8. Correlate findings with other available security logs.
9. Escalate according to the organization's incident
   response policy if suspicious activity is identified.

Multiple authentication failures alone should not
automatically result in account suspension or IP blocking.

Response actions should be based on the investigation
findings and the applicable security policy.

## 14. Lessons Learned

- An alert is not necessarily a security incident.
- A successful login after failed attempts requires context.
- Source IP addresses help identify connection sources,
  but do not prove the identity of the person responsible.
- MITRE ATT&CK mappings support investigations but do
  not independently confirm malicious activity.
- Multiple telemetry sources can describe the same action.
- Original system logs can validate SIEM findings.
- Evidence correlation is essential for accurate alert triage.

## 15. Skills Demonstrated

- SIEM Monitoring
- Wazuh Threat Hunting
- SSH Authentication Analysis
- Linux Log Analysis
- DQL Filtering
- Security Alert Triage
- Event Correlation
- MITRE ATT&CK Mapping
- Incident Classification
- Evidence Collection
- Security Investigation Documentation

## 16. Conclusion

This lab demonstrated the investigation of authentication
events within a controlled SOC home lab.

The exercise showed how a SOC analyst can review security
findings, validate original logs, correlate authentication
activity and distinguish authorized behavior from
potential security threats.

The reviewed activity was classified as a Benign True
Positive, and no escalation was required.
