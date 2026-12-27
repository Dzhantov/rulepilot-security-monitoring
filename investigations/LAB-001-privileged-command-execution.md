# LAB-001 — Privileged Command Execution Investigation

## 1. Investigation Overview

| Field | Details |
|---|---|
| Investigation ID | LAB-001 |
| Date | December 21, 2026 |
| Category | Privileged Command Execution |
| SIEM | Wazuh 5.0.0 |
| Severity | Low |
| Classification | Benign True Positive |
| Status | Closed |

## 2. Objective

Investigate a privileged command execution alert,
identify the responsible user, correlate related
authentication events, and determine whether the
activity represents legitimate administrative behavior
or a potential security incident.

## 3. Lab Environment

- Windows physical host
- Oracle VirtualBox
- Amazon Linux 2023
- Wazuh 5.0.0
- SSH connectivity
- Host-only virtual network

| Asset | IP Address |
|---|---|
| Windows Host | 192.168.56.1 |
| Wazuh Server | 192.168.56.101 |

## 4. Alert Detection

The Wazuh Threat Hunting module generated a finding
related to privileged command execution.

| Field | Value |
|---|---|
| wazuh.rule.title | Sudo command executed - wazuh-user |
| wazuh.rule.level | low |
| wazuh.agent.name | wazuh |
| wazuh.integration.category | system-activity |
| wazuh.integration.name | system-auth, auditd |

## 5. Evidence Collection

### Evidence 1 - Successful SSH Authentication

Original log excerpt:

```text
Dec 21 13:39:35 wazuh sshd-session[12644]:
Accepted password for wazuh-user from
192.168.56.1 port 59192 ssh2
```

Extracted information:

| Field | Value |
|---|---|
| User | wazuh-user |
| Source IP | 192.168.56.1 |
| Source Port | 59192 |
| Protocol | SSH |
| Authentication Method | Password |
| Authentication Result | Successful |
| Process ID | 12644 |

The source IP corresponds to the Windows host
configured in the private virtual network.

### Evidence 2 - Privileged Command Execution

Original log excerpt, formatted for readability:

```text
wazuh-user : TTY=pts/0 ;
PWD=/home/wazuh-user ;
USER=root ;
COMMAND=/usr/bin/grep
^WAZUH_INDEXER_ADMIN_PASSWORD=
/etc/wazuh-indexer/export/credentials.env
```

Extracted information:

| Field | Value |
|---|---|
| Initiating User | wazuh-user |
| Target Execution User | root |
| Terminal | pts/0 |
| Working Directory | /home/wazuh-user |
| Executable | /usr/bin/grep |
| Action | Credential configuration file lookup |

The command was executed using elevated privileges
through sudo.

No actual credential values are included in this report.

## 6. Investigation Timeline

The following timeline compares the original event
timestamps (event.start) with the finding timestamps
(@timestamp) displayed in the Wazuh Dashboard.

All timestamps are displayed in local time (UTC+2).

| Event Time (event.start) | Finding Timestamp (@timestamp) | Event |
|---|---|---|
| 15:35:22 | 15:35:24 | Local privileged command execution (tty1) |
| 15:39:35 | 15:39:39 | Successful SSH authentication |
| 15:39:48 | 15:39:59 | Remote privileged command execution (pts/0) |

Approximately 13 seconds elapsed between successful
SSH authentication and the subsequent privileged
command execution.

The corresponding findings were recorded approximately
20 seconds apart according to their @timestamp values.

This difference highlights the importance of
distinguishing original event timestamps from
finding timestamps during security investigations.

```mermaid
flowchart TD
    A["15:35:22 - Local Sudo Execution"]
    B["15:39:35 - Successful SSH Authentication"]
    C["Source IP: 192.168.56.1"]
    D["13 seconds later"]
    E["15:39:48 - Remote Sudo Execution"]
    F["Effective user: root"]
    G["Alert Triage"]
    H["Benign True Positive"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

## 7. Investigation Analysis

The investigation focused on the following questions:

- Who initiated the command?
- Which command was executed?
- Was the command executed with elevated privileges?
- What was the source of the preceding authentication?
- Was the activity expected and authorized?
- Is there evidence of malicious activity?

The recorded authentication originated from the
known Windows host.

The privileged command was executed by wazuh-user
with root privileges and targeted a configuration
file containing Wazuh credentials.

Although access to credential files can represent
suspicious activity, the action was confirmed as
part of the authorized initial configuration of
the Wazuh environment.

## 8. Alert Classification

**Classification: Benign True Positive**

Wazuh correctly identified the execution of a
privileged command.

However, the activity was legitimate and expected
within the context of the laboratory setup.

The observed evidence did not indicate an
unauthorized privilege escalation or confirmed
security incident.

## 9. Recommended Actions

- Document the investigation findings.
- Close the alert as authorized administrative activity.
- No incident escalation is required for this exercise.
- Continue monitoring privileged account activity.
- Restrict access to sensitive credential files.
- Investigate unexpected privileged commands in
  future security events.

## 10. Investigation Limitations

Temporal proximity and matching usernames support
the relationship between the authentication and
privileged command execution events.

However, a shared session identifier or direct
process relationship was not independently verified.

The command execution log does not independently
prove the success or output of the command.

The raw authentication log and Dashboard timestamps
also differ due to possible timezone conversion
and event-processing latency.

## 11. Lessons Learned

- Privileged command execution does not necessarily
  represent malicious activity.
- Alert severity alone is insufficient to determine
  whether a security incident occurred.
- User identity, permissions, source IP, command
  details, and operational context are important
  factors in alert triage.
- Multiple log sources can provide complementary
  evidence about the same activity.
- Investigation conclusions should distinguish
  observed evidence from assumptions.

## 12. Skills Demonstrated

- SIEM monitoring
- Security alert triage
- Linux log analysis
- SSH authentication analysis
- Privileged command investigation
- Event correlation
- Timeline reconstruction
- Alert classification
- Security investigation documentation

## 13. Conclusion

The investigation identified legitimate administrative
activity performed during the configuration of the
Wazuh home lab.

The alert was classified as a Benign True Positive
and closed without escalation.

All actions were performed within an authorized,
controlled laboratory environment.

## 14. Investigation Evidence

### Evidence 01 - Threat Hunting Overview

Overview of collected security findings in Wazuh
during the last 30 days.

![Threat Hunting Overview](../evidence/lab-001/01-threat-hunting-overview.png)

### Evidence 02 - Local Privileged Command Execution

The system-auth integration recorded a privileged
command executed by wazuh-user with root privileges
through the local Linux terminal (tty1).

- Event time: 15:35:22
- Process ID: 11510
- Effective user: root

![Local Sudo Execution](../evidence/lab-001/02-local-sudo-execution.png)

### Evidence 03 - Successful SSH Authentication

Successful SSH authentication originating from
the known Windows host within the private
virtual network.

- Event time: 15:39:35
- Source IP: 192.168.56.1
- Source port: 59192
- Authentication result: Success

![Successful SSH Authentication](../evidence/lab-001/03-successful-ssh-authentication.png)

### Evidence 04 - Remote Privileged Command Execution

Privileged command execution through the remote
terminal (pts/0), observed 13 seconds after
successful SSH authentication.

- Event time: 15:39:48
- Process ID: 12803
- Initiating user: wazuh-user
- Effective user: root

![Remote Sudo Execution](../evidence/lab-001/04-remote-sudo-execution.png)
