# Incident Report 06 — Process Creation Monitoring

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | SOC-006 |
| Incident Type | Process Creation |
| Endpoint | Windows-10-Endpoint |
| Agent ID | 001 |
| Endpoint IP | 192.168.56.102 |
| Windows Event ID | 4688 |
| Wazuh Rule ID | 67027 |
| Alert Level | 3 |
| Created Process | notepad.exe |
| Parent Process | powershell.exe |
| Status | Closed — Authorized Lab Activity |

## 2. Objective

To monitor process creation events, investigate parent-child process relationships and understand how process execution can be analyzed during SOC investigations.

## 3. Lab Configuration

Process creation auditing was enabled on the Windows 10 virtual machine using the following command:

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
```

The audit policy was verified to ensure that successful process creation events were recorded.

## 4. Simulation

Notepad was launched through an elevated PowerShell session on the Windows 10 endpoint.

Windows generated Event ID 4688 to record the creation of the new process.

## 5. Detection

Wazuh successfully collected the Windows Security event and generated an alert with the description:

A process was created.

The following search query was used to identify the Notepad process creation event:

`data.win.system.eventID:4688 AND data.win.eventdata.newProcessName:*notepad.exe`

## 6. Investigation Findings

| Field | Observed Value |
|---|---|
| New Process | notepad.exe |
| Parent Process | powershell.exe |
| New Process ID | 4716 |
| Parent Process ID | 7800 |
| User Account | scorp |
| Token Elevation Type | Type 2 — Elevated |
| Integrity Level | High |
| Wazuh Rule ID | 67027 |
| Alert Level | 3 |

### Process Relationship

PowerShell (Parent Process) → Notepad (Child Process)

The process identifiers and execution details were reviewed to correlate the original Windows Security event with the Wazuh alert.

The command-line field was not available in the investigated event.

## 7. Incident Classification

The process creation activity was classified as authorized and benign lab activity.

Notepad was intentionally launched through PowerShell to validate process creation monitoring.

Although PowerShell can be used to launch malicious processes, the observed activity did not establish evidence of malicious execution.

No MITRE ATT&CK mapping was displayed for the investigated Wazuh rule.

## 8. Response and Recommendations

No containment or escalation was required.

In a production environment, a SOC analyst should:

- Review newly created processes and their executable paths.
- Investigate unusual parent-child process relationships.
- Identify the user responsible for process execution.
- Review process privileges and integrity levels.
- Examine command-line arguments when available.
- Correlate suspicious processes with PowerShell, authentication and network events.
- Escalate activity when supporting evidence indicates malicious execution.

## 9. Supporting Evidence

![Windows Process Creation Event](../screenshots/26-windows-process-creation-event.png)

![Wazuh Process Creation Detection](../screenshots/27-wazuh-process-creation-detection.png)

![Process Execution Details](../screenshots/28a-process-creation-process-details.png)

![Windows Event Details](../screenshots/28b-process-creation-windows-event-details.png)

![Wazuh Rule Details](../screenshots/28c-process-creation-wazuh-rule-details.png)

## 10. Lessons Learned

This investigation helped me understand Windows process creation auditing, parent-child process relationships, process identifiers, execution privileges and SIEM-based process monitoring.

It also demonstrated the importance of investigating process context before classifying execution activity as malicious.