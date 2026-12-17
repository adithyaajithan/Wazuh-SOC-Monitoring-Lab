# Incident Report 05 — PowerShell Activity Monitoring

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | SOC-005 |
| Incident Type | PowerShell Activity |
| Endpoint | Windows-10-Endpoint |
| Agent ID | 001 |
| Endpoint IP | 192.168.56.102 |
| Windows Event ID | 4104 |
| Wazuh Rule ID | 91815 |
| Alert Level | 4 |
| Executed Command | Get-Process |
| MITRE ATT&CK | T1057 — Process Discovery |
| Status | Closed — Authorized Lab Activity |

## 2. Objective

To monitor PowerShell script execution, investigate scripting activity and understand how PowerShell can be used for system discovery.

## 3. Lab Configuration

PowerShell Script Block Logging was enabled on the Windows 10 virtual machine.

The Wazuh agent configuration file, ossec.conf, was updated to collect events from the following Windows event channel:

`Microsoft-Windows-PowerShell/Operational`

The Wazuh agent service was restarted to apply the configuration changes.

## 4. Simulation

The following PowerShell command was executed on the Windows 10 endpoint:

```powershell
Get-Process
```

This command retrieves information about running processes on the system.

Windows generated Event ID 4104 to record the PowerShell script block activity.

## 5. Detection

Wazuh successfully collected the PowerShell event and generated an alert.

The following search query was used:

`data.win.system.eventID:4104`

The detected activity was associated with Wazuh Rule ID 91815 and alert level 4.

## 6. Investigation Findings

The investigation focused on:

- PowerShell script block content.
- Executed command.
- Endpoint information.
- Windows event details.
- Wazuh rule ID and alert level.
- MITRE ATT&CK mapping.

Although Get-Process is a legitimate administrative command, attackers may also use it to identify running applications, services and security-related processes.

## 7. MITRE ATT&CK Mapping

- Tactic: Discovery (TA0007)
- Technique: Process Discovery (T1057)

The command demonstrated activity associated with process discovery. This mapping does not establish malicious intent.

## 8. Incident Classification

The activity was classified as authorized and benign lab activity.

The command was intentionally executed to validate PowerShell monitoring and detection capabilities.

No containment or escalation was required.

## 9. Recommendations

In a production environment, a SOC analyst should:

- Review the executed PowerShell commands.
- Identify the user and endpoint associated with the activity.
- Investigate suspicious or obfuscated scripts.
- Correlate PowerShell activity with process creation and network events.
- Escalate activity when evidence indicates malicious script execution.
- Maintain PowerShell Script Block Logging for improved visibility.

## 10. Supporting Evidence

![Windows PowerShell Script Block Event](../screenshots/22-windows-powershell-script-block-event.png)

![PowerShell Event Channel Configuration](../screenshots/23-powershell-event-channel-configuration.png)

![Wazuh PowerShell Activity Detection](../screenshots/24-wazuh-powershell-activity-detection.png)

![PowerShell Script Block Details](../screenshots/25a-powershell-script-block-details.png)

![Wazuh Rule and MITRE Details](../screenshots/25b-powershell-rule-mitre-details.png)

## 11. Lessons Learned

This investigation helped me understand PowerShell Script Block Logging, Wazuh event channel configuration, script analysis, process discovery and MITRE ATT&CK mapping.

It also provided practical experience in troubleshooting