# Wazuh SOC Monitoring Home Lab

## Project Overview

This project is a hands-on Security Operations Center (SOC) home lab built using Wazuh and Windows 10. The objective was to gain practical experience in endpoint monitoring, Windows event log analysis, security alert investigation, incident triage and remediation verification.

Seven controlled security scenarios were performed to understand how endpoint activities are detected and investigated using a SIEM platform.

## Lab Architecture

![Lab Architecture](architecture/wazuh-lab-architecture.png)

## Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization | Oracle VirtualBox |
| SIEM Platform | Wazuh |
| Server | Ubuntu Server 24.04 |
| Endpoint | Windows 10 Pro |
| Wazuh Server IP | 192.168.56.101 |
| Windows Endpoint IP | 192.168.56.102 |
| Agent Name | Windows-10-Endpoint |
| Agent ID | 001 |
| Agent Version | 4.14.10 |
| Network | NAT and Host-Only |

## Project Objectives

- Configure a functional Wazuh monitoring environment.
- Integrate a Windows endpoint with the Wazuh server.
- Collect and investigate Windows security events.
- Understand alert severity and rule classification.
- Differentiate normal activity from suspicious behaviour.
- Verify endpoint protection and remediation actions.
- Document security investigations with supporting evidence.

## Endpoint Integration

The Wazuh agent was installed on Windows 10 and successfully connected to the Wazuh manager.

![Wazuh Agent Connected](screenshots/01-wazuh-agent-connected.png)

## Security Scenarios

| Scenario | Event ID | Result |
|---|---|---|
| Failed logon detection | 4625 | Detected |
| Successful logon monitoring | 4624 | Detected |
| User account creation | 4720 | Detected |
| Privilege escalation simulation | 4732, 4733 | Detected and reversed |
| PowerShell activity monitoring | 4104 | Detected |
| Process creation monitoring | 4688 | Detected |
| Malware detection and remediation | 1116, 1117 | Detected and quarantined |

### 1. Failed Logon Detection

Investigated failed authentication attempts using Windows Security Event ID 4625 and Wazuh Rule ID 60122.

Reviewed authentication details, source IP addresses, logon types and failure reasons. Local failed login attempts were not automatically classified as remote brute-force attacks.

### 2. Successful Logon Monitoring

Investigated successful authentication events using Event ID 4624 to understand normal user authentication and establish a basic understanding of legitimate endpoint activity.

### 3. User Account Creation

Monitored local user account creation using Event ID 4720 and investigated the associated account management activity.

### 4. Privilege Escalation Simulation

Simulated a local privilege change by adding a test user to the Administrators group.

Investigated Event ID 4732 and verified the reversal of the privilege change using Event ID 4733.

### 5. PowerShell Activity Monitoring

Enabled PowerShell Script Block Logging and configured Wazuh to collect PowerShell Operational logs.

Investigated Event ID 4104 to understand how PowerShell commands can be monitored for potentially suspicious activity.

### 6. Process Creation Monitoring

Enabled process creation auditing and investigated Event ID 4688.

Analyzed process names, parent processes, process identifiers and user context by launching Notepad through PowerShell.

### 7. Malware Detection and Remediation

Used the harmless EICAR antivirus test file to simulate a malware detection event.

Microsoft Defender detected and quarantined the test file, while Wazuh collected both detection and remediation events.

| Activity | Event ID | Wazuh Rule | Level |
|---|---|---|---|
| Malware detection | 1116 | 62123 | 12 |
| Remediation | 1117 | 62124 | 3 |

The test confirmed endpoint protection and SIEM visibility of antivirus activity without using real malware.

## SOC Investigation Workflow

1. Generate controlled security activity.
2. Identify the corresponding Windows event.
3. Search for the event in Wazuh.
4. Investigate alert details and severity.
5. Review user, process and endpoint information.
6. Classify the activity based on available evidence.
7. Verify remediation where applicable.
8. Document investigation findings.

## Tools and Technologies

- Wazuh SIEM
- Ubuntu Server
- Windows 10
- Oracle VirtualBox
- Windows Event Logs
- Windows PowerShell
- Microsoft Defender Antivirus
- Windows Audit Policies
- MITRE ATT&CK framework

## Skills Gained

- SIEM monitoring and alert analysis
- Windows security event investigation
- Endpoint monitoring
- Authentication log analysis
- Alert triage and classification
- User account and privilege monitoring
- PowerShell and process activity analysis
- Antivirus detection and remediation verification
- Security incident documentation
- Basic SIEM troubleshooting

## Repository Structure

- architecture/ — Lab architecture diagram
- screenshots/ — Security monitoring and investigation evidence
- incident-reports/ — Individual security investigation reports
- README.md — Project overview and documentation
## Detailed Investigation Reports

The following reports document the security simulations, alert investigations, supporting evidence, incident classifications and remediation activities performed in this lab.

| No. | Investigation Report | Windows Event ID |
|---|---|---|
| 01 | [Failed Logon Detection](incident-reports/01-failed-logon-detection.md) | 4625 |
| 02 | [Successful Logon Monitoring](incident-reports/02-successful-logon-monitoring.md) | 4624 |
| 03 | [User Account Creation](incident-reports/03-user-account-creation.md) | 4720 |
| 04 | [Privilege Escalation and Remediation](incident-reports/04-privilege-escalation-remediation.md) | 4732, 4733 |
| 05 | [PowerShell Activity Monitoring](incident-reports/05-powershell-activity-monitoring.md) | 4104 |
| 06 | [Process Creation Monitoring](incident-reports/06-process-creation-monitoring.md) | 4688 |
| 07 | [Malware Detection and Remediation](incident-reports/07-malware-detection-remediation.md) | 1116, 1117 |

## Conclusion

This project helped me develop a practical understanding of SOC monitoring, Windows security logs, alert investigation and endpoint protection.

It also provided experience in troubleshooting log collection issues and documenting security events in a structured manner.

## Disclaimer

All activities were performed in a controlled personal virtual lab for educational purposes. No unauthorized systems were targeted, and no real malware was used.

## Author

**Adithya K A**

CEH v13 Certified | Aspiring SOC Analyst