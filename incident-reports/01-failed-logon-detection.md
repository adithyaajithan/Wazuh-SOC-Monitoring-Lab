# Incident Report 01 — Failed Logon Detection

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | SOC-001 |
| Incident Type | Authentication Failure |
| Endpoint | Windows-10-Endpoint |
| Agent ID | 001 |
| Endpoint IP | 192.168.56.102 |
| Windows Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Alert Level | 5 |
| Status | Closed — Authorized Lab Activity |

## 2. Objective

To investigate failed authentication attempts using Windows Security logs and Wazuh SIEM.

## 3. Simulation

Controlled failed login attempts were performed on the Windows 10 virtual machine to generate authentication failure events.

## 4. Detection

Wazuh successfully collected Windows Event ID 4625 and generated alerts with the following description:

Logon Failure - Unknown user or bad password.

The following search query was used:

`data.win.system.eventID:4625`

## 5. Investigation Findings

- Wazuh recorded 12 matching failed logon alerts during the selected 30-day monitoring period.
- The alerts were associated with the monitored Windows endpoint.
- Previously investigated events included the loopback IP address 127.0.0.1.
- The observed local authentication failures did not establish evidence of a remote brute-force attack.
- Multiple failed authentication events require additional context before being classified as malicious activity.

## 6. Incident Classification

The investigated simulation was classified as authorized lab activity.

The detection correctly identified failed authentication attempts. However, a failed login alert alone does not confirm an attack.

## 7. Response and Recommendations

No containment or escalation was required for the controlled simulation.

In a production environment, an analyst should:

- Investigate the affected user account.
- Review the source IP address and logon type.
- Check the frequency of authentication failures.
- Correlate failed attempts with successful logon events.
- Escalate if additional evidence indicates unauthorized access attempts.

## 8. Supporting Evidence

![Windows Failed Logon Event](../screenshots/08-Windows-Failed-Logon-Event.png)

![Wazuh Failed Logon Detection](../screenshots/09-wazuh-failed-logon-detection.png)

![Authentication Details](../screenshots/10a-failed-logon-authentication-details.png)

![Windows Event Details](../screenshots/10b-failed-logon-windows-event-details.png)

![Wazuh Rule Details](../screenshots/10c-failed-logon-rule-mitre-details.png)

## 9. Lessons Learned

This investigation helped me understand Windows authentication failure events, SIEM alert severity, source IP analysis and the importance of reviewing contextual evidence before classifying an alert as a security incident.