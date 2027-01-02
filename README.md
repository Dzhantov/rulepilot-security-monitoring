# RulePilot Security Monitoring Lab

![Status](https://img.shields.io/badge/Status-In_Progress-blue)
![Wazuh](https://img.shields.io/badge/Wazuh-5.0.0-005571)
![Linux](https://img.shields.io/badge/Linux-Amazon_Linux_2023-orange)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Virtualization-blue)
![Focus](https://img.shields.io/badge/Focus-Blue_Team-green)

## Project Overview

A hands-on cybersecurity home lab focused on Security
Operations (SOC), security monitoring, log analysis,
alert triage, and incident investigation.

The project simulates common security events in a
controlled environment and uses Wazuh to investigate,
correlate, classify, and document security findings.

The long-term objective is to extend the laboratory
with security automation and monitoring capabilities
for my existing web application, RulePilot.app.

## Project Objectives

- Build and configure a functional SIEM environment.
- Monitor and investigate security events.
- Analyze authentication and authorization activity.
- Perform alert triage and event correlation.
- Investigate suspicious activities using system logs.
- Map security findings to MITRE ATT&CK techniques.
- Document investigation findings and conclusions.
- Develop security automation capabilities.
- Extend monitoring to a real web application.

## Technology Stack

| Technology | Purpose |
|---|---|
| Wazuh 5.0.0 | SIEM and security monitoring |
| Oracle VirtualBox | Virtualization |
| Amazon Linux 2023 | Wazuh server operating system |
| Windows | Physical host and SSH client |
| PowerShell | Remote administration and network diagnostics |
| SSH | Secure remote access |
| Linux Auditd | Operating system security auditing |
| DQL | Searching and filtering security findings |
| MITRE ATT&CK | Threat classification framework |
| GitHub | Documentation and version control |

## Lab Architecture

The environment uses a virtualized Wazuh server
running on a Windows physical host.

```mermaid
flowchart TD
    A["Windows Host<br/>192.168.56.1"]
    B["Host-only Network"]
    C["VirtualBox - Amazon Linux 2023<br/>192.168.56.101"]
    D["Linux Wazuh Agent"]
    E["Wazuh Manager"]
    F["Wazuh Indexer"]
    G["Wazuh Dashboard"]
    H["Internet"]
    I["NAT Adapter"]

    A <-->|SSH / HTTPS| B
    B <--> C
    C --> D
    D --> E
    E --> F
    F --> G
    C --> I
    I --> H
```

### Virtual Machine Configuration

| Resource | Configuration |
|---|---|
| CPU | 4 vCPU |
| RAM | 8 GB |
| Virtual Disk | 50 GB |
| Network Adapter 1 | NAT |
| Network Adapter 2 | Host-only |
| Operating System | Amazon Linux 2023 |

### Security Considerations

- Private host-only network for lab communication.
- NAT for outbound internet connectivity.
- SSH for encrypted remote administration.
- HTTPS access to the Wazuh Dashboard.
- No intentional public exposure of SIEM services.
- Sensitive credentials excluded from the repository.

## Security Investigations

Each investigation documents the observed activity,
collected evidence, investigation methodology,
classification, limitations, and recommendations.

### Production Security Investigations

Investigations of real security-related events observed
in the production environment of RulePilot.app.

| ID | Investigation | Classification | Severity | Status |
|---|---|---|---|---|
| CASE-001 | [Production Bot Investigation](investigations/CASE-001-production-bot-investigation.md) | Benign Activity | Low | Completed |

| ID | Investigation | Status |
|---|---|---|
| LAB-001 |  [Privileged Command Execution](investigations/LAB-001-privileged-command-execution.md) | Completed |
| LAB-002 | [SSH Authentication Failure Investigation](investigations/LAB-002-ssh-authentication-investigation.md) | Completed |
| LAB-003 | File Integrity Monitoring | Planned |
| LAB-004 | Windows Account Monitoring | Planned |
| LAB-005 | Vulnerability Detection | Planned |
| LAB-006 | Asset and Account Inventory | Planned |
| LAB-007 | Phishing Email Investigation | Planned |
| LAB-008 | Custom Detection Rules | Planned |
| LAB-009 | Python Log Analysis | Planned |
| LAB-010 | RulePilot Application Monitoring | Planned |

## Skills Demonstrated

- SIEM configuration and administration
- Linux fundamentals
- Network troubleshooting
- Authentication log analysis
- SSH authentication investigation
- Privileged command investigation
- Alert triage and classification
- False positive and benign true positive assessment
- Event correlation
- Timeline reconstruction
- Log normalization
- Multi-source log analysis (system-auth and auditd)
- MITRE ATT&CK interpretation
- Security investigation documentation
- SIEM log ingestion troubleshooting
- Linux process and service diagnostics
- Root cause analysis
- API health checks
- Service recovery and validation
- Production web traffic monitoring
- Web Application Firewall (WAF) analysis
- IP address and ASN investigation
- Forward-Confirmed Reverse DNS (FCrDNS)
- TLS fingerprint analysis (JA4)
- OSINT and Threat Intelligence
- VirusTotal and AbuseIPDB analysis
- Bot identification and attribution
- Security risk assessment

## Project Roadmap

### Phase 1 - SOC Fundamentals

- [x] Configure VirtualBox environment
- [x] Deploy Wazuh SIEM
- [x] Configure virtual networking
- [x] Establish SSH connectivity
- [x] Access Wazuh Dashboard
- [x] Investigate privileged command execution
- [x] Complete authentication investigation
- [x] Investigate SIEM log ingestion failure
- [x] Restore Wazuh Engine functionality
- [ ] Complete end-to-end recovery validation
- [ ] Document SIEM troubleshooting investigation
- [ ] Configure trusted Dashboard TLS certificate
- [ ] Deploy Windows Wazuh Agent

### Phase 2 - Detection and Investigation

- [ ] Windows Security Event Log monitoring
- [ ] File Integrity Monitoring
- [ ] Vulnerability Detection
- [ ] Asset and account inventory
- [ ] Phishing investigation
- [ ] Custom detection rules
- [ ] Incident investigation reports

### Phase 3 - Security Automation

- [ ] Python-based log processing
- [ ] Automated event correlation
- [ ] Event deduplication
- [ ] Automated validation of detection rules
- [ ] RulePilot application log monitoring
- [ ] AI-assisted security analysis

## Author

**Teodor Dzhantov**

Middle QA Automation Engineer with a professional
background in law enforcement and investigations.

Currently developing practical cybersecurity skills
with a focus on Security Operations, Security
Automation, Digital Forensics and Incident Response
(DFIR), Application Security, and AI Security.

This project combines my experience in software
testing, automation, analytical thinking, and
investigative work.

## Disclaimer

This project is intended for educational and
professional development purposes.

All security simulations are performed within
an authorized, controlled laboratory environment.

No passwords, API keys, access tokens, personal
information, or sensitive production logs are
published in this repository.
