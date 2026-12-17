# Incident Report 03 — User Account Creation

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | SOC-003 |
| Incident Type | User Account Creation |
| Endpoint | Windows-10-Endpoint |
| Agent ID | 001 |
| Endpoint IP | 192.168.56.102 |
| Windows Event ID | 4720 |
| Created Account | SOC_TestUser |
| MITRE ATT&CK | T1136.001 — Create Account: Local Account |
| Status | Closed — Authorized Lab Activity |

## 2. Objective

To monitor and investigate local user account creation using Windows Security logs and Wazuh SIEM.

## 3. Simulation

A new local user account named SOC_TestUser was created on the Windows 10 virtual machine as part of a controlled security simulation.

Windows generated Event ID 4720 to record the account creation activity.

## 4. Detection

Wazuh successfully collected the Windows Security event and generated an alert associated with user account creation.

The following search query was used to identify the event:

`data.win.system.eventID:4720`

## 5. Investigation Findings

The investigation focused on the following information:

- Newly created user account.
- Account responsible for creating the new user.
- Endpoint name and IP address.
- Windows Event ID.
- Event timestamp.
- Wazuh alert details.
- MITRE ATT&CK classification.

Unauthorized account creation may indicate an attempt to maintain persistent access to a compromised system.

## 6. MITRE ATT&CK Mapping

- Tactic: Persistence (TA0003)
- Technique: Create Account (T1136)
- Sub-technique: Local Account (T1136.001)

This mapping represents the potential adversarial use of local account creation. The simulated activity itself was authorized.

## 7. Incident Classification

The account creation was classified as authorized lab activity.

The account was intentionally created for security monitoring and subsequent privilege escalation testing.

## 8. Response and Recommendations

No immediate containment or escalation was required for this authorized simulation.

In a production environment, a SOC analyst should:

- Verify whether the account creation was authorized.
- Identify the administrator responsible for creating the account.
- Review the new account's group memberships and privileges.
- Monitor subsequent authentication activity.
- Escalate unauthorized account creation for further investigation.

## 9. Supporting Evidence

![Windows User Account Creation](../screenshots/14-windows-user-account-creation.png)

![Wazuh User Account Creation Detection](../screenshots/15-wazuh-user-account-creation-detection.png)

![User Creation Account Details](../screenshots/16a-user-creation-account-details.png)

![User Creation Event Details](../screenshots/16b-user-creation-event-details.png)

![MITRE ATT&CK Analysis](../screenshots/16c-user-creation-mitre-analysis.png)

## 10. Lessons Learned

This investigation helped me understand Windows user account auditing, account creation monitoring, Wazuh alert investigation and the importance of detecting unauthorized accounts that could be used for persistence.