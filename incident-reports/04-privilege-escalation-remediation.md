# Incident Report 04 — Privilege Escalation and Remediation

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | SOC-004 |
| Incident Type | Administrative Privilege Modification |
| Endpoint | Windows-10-Endpoint |
| Agent ID | 001 |
| Endpoint IP | 192.168.56.102 |
| Target Account | SOC_TestUser |
| Target Group | Administrators |
| Detection Event ID | 4732 |
| Remediation Event ID | 4733 |
| Status | Closed — Remediated |

## 2. Objective

To detect changes to privileged group memberships, investigate potential privilege escalation activity and verify remediation using Windows Security logs and Wazuh SIEM.

## 3. Simulation

The previously created local user account, SOC_TestUser, was added to the local Administrators group on the Windows 10 virtual machine.

This simulated a potential privilege escalation scenario within the authorized lab environment.

Windows generated Event ID 4732 to record the addition of a member to a security-enabled local group.

## 4. Detection

Wazuh collected the Windows Security event and generated an alert associated with the group membership modification.

The following search query was used:

`data.win.system.eventID:4732`

## 5. Investigation Findings

The investigation focused on:

- Account added to the Administrators group.
- Account responsible for modifying group membership.
- Target security group.
- Endpoint name and IP address.
- Windows event details.
- Wazuh alert information.
- MITRE ATT&CK classification.

Adding an unauthorized user to the Administrators group could provide elevated privileges and allow further system modifications.

## 6. MITRE ATT&CK Mapping

- Technique: Account Manipulation (T1098)
- Sub-technique: Additional Local or Domain Groups (T1098.007)
- Relevant tactics: Persistence and Privilege Escalation.

This mapping describes the potential adversarial use of group membership modification.

## 7. Remediation

The SOC_TestUser account was manually removed from the local Administrators group to revoke its administrative privileges.

Windows generated Event ID 4733 to record the removal of a member from a security-enabled local group.

The remediation event was verified in Wazuh using:

`data.win.system.eventID:4733`

Wazuh generated the following remediation alert:

| Field | Details |
|---|---|
| Windows Event ID | 4733 |
| Wazuh Rule ID | 60154 |
| Alert Level | 12 |
| Remediation Action | Removal from Administrators group |
| Result | Group membership removal recorded |

## 8. Incident Classification

The activity was classified as an authorized privilege escalation simulation.

The elevated group membership was revoked, and the removal event was successfully verified through Wazuh.

## 9. Recommendations

In a production environment, a SOC analyst should:

- Verify whether administrative group changes are authorized.
- Investigate the account responsible for the modification.
- Review recent authentication and account creation events.
- Revoke unauthorized privileges according to incident response procedures.
- Apply the principle of least privilege.
- Monitor privileged accounts for suspicious activity.

## 10. Supporting Evidence

![Windows Privilege Escalation Event](../screenshots/17-windows-privilege-escalation-event.png)

![Wazuh Privilege Escalation Detection](../screenshots/18-wazuh-privilege-escalation-detection.png)

![Privilege Escalation Account Details](../screenshots/19a-privilege-escalation-account-details.png)

![Privilege Escalation Event Details](../screenshots/19b-privilege-escalation-event-details.png)

![MITRE ATT&CK Analysis](../screenshots/19c-privilege-escalation-mitre-analysis.png)

![Windows Privilege Remediation](../screenshots/20-windows-privilege-escalation-remediation.png)

![Wazuh Privilege Remediation](../screenshots/21-wazuh-privilege-escalation-remediation.png)

## 11. Lessons Learned

This investigation helped me understand administrative privilege monitoring, Windows group membership auditing, privilege escalation detection, alert investigation and remediation verification using Wazuh SIEM.