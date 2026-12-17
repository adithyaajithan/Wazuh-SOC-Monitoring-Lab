# Incident Report 02 — Successful Logon Monitoring

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | SOC-002 |
| Incident Type | Successful Authentication |
| Endpoint | Windows-10-Endpoint |
| Agent ID | 001 |
| Endpoint IP | 192.168.56.102 |
| Windows Event ID | 4624 |
| Classification | Legitimate User Activity |
| Status | Closed — Authorized Lab Activity |

## 2. Objective

To investigate successful authentication events and understand normal user login activity using Windows Security logs and Wazuh SIEM.

## 3. Simulation

A successful login was performed on the Windows 10 virtual machine using valid user credentials.

Windows generated Event ID 4624 to record the successful authentication.

## 4. Detection

Wazuh collected the Windows authentication event from the monitored endpoint.

The following search query can be used to identify successful logon events:

`data.win.system.eventID:4624`

## 5. Investigation Findings

The investigation focused on the following authentication information:

- User account associated with the login.
- Source IP address.
- Logon type.
- Authentication method.
- Event timestamp.
- Wazuh alert classification.

Successful authentication does not automatically indicate malicious activity. However, unexpected login locations, unusual login times or successful authentication following repeated failures may require further investigation.

## 6. Incident Classification

The investigated login was classified as legitimate user activity within the controlled lab environment.

No unauthorized access was established during this simulation.

## 7. Response and Recommendations

No containment or escalation was required.

In a production environment, a SOC analyst should:

- Verify the identity of the authenticated user.
- Review the source IP address and logon type.
- Correlate successful logins with previous authentication failures.
- Investigate unusual login patterns.
- Escalate when evidence suggests unauthorized access.

## 8. Supporting Evidence

![Windows Successful Logon Event](../screenshots/11-windows-successful-logon-event.png)

![Wazuh Successful Logon Detection](../screenshots/12-wazuh-successful-logon-detection.png)

![Authentication Details](../screenshots/13a-successful-logon-authentication-details.png)

![Windows Event Details](../screenshots/13b-successful-logon-windows-event-details.png)

![Wazuh Rule Details](../screenshots/13c-successful-logon-wazuh-rule-details.png)

## 9. Lessons Learned

This investigation helped me understand successful authentication events, normal user activity, authentication log analysis and the importance of correlating successful and failed login events during SOC investigations.