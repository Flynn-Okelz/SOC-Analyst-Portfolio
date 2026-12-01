
# Phase 3 – Security Event Monitoring

## 1. Overview

This phase focuses on configuring and validating security event monitoring on a Windows endpoint using Wazuh Cloud.

The objective was to collect Windows security events, monitor relevant system activity, detect potentially suspicious behaviour, and develop a custom detection rule to extend Wazuh's built-in monitoring capabilities.

## 2. Monitoring Environment

| Component | Configuration |
|---|---|
| Endpoint | Dell Latitude E5470 |
| Operating System | Windows 11 Pro |
| SIEM Platform | Wazuh Cloud |
| Wazuh Agent | 4.14.10 |
| Agent Name | DELL-E5470-SentinelSOC |
| Monitoring Channels | Security, System, Application |
| Additional Channel | Microsoft-Windows-PowerShell/Operational |

## 3. Security Event Monitoring

The following monitoring activities were configured and tested:

| Monitoring Area | Windows Event ID | Description |
|---|---|---|
| Successful logon | 4624 | Successful account authentication |
| Failed logon | 4625 | Failed account authentication |
| User account modification | 4738 | User account changed |
| Group membership addition | 4732 | Member added to a local security group |
| Group membership removal | 4733 | Member removed from a local security group |
| Service configuration change | 7040 | Windows service startup configuration changed |
| Service installation | 7045 | New Windows service installed |
| Process creation | 4688 | New process created |
| PowerShell script block | 4104 | PowerShell script block logged |

## 4. Detection and Validation Scenarios

### 4.1 Authentication Monitoring

Controlled successful and unsuccessful interactive logon attempts were generated on the Windows endpoint.

Wazuh detected:
- Successful logons using Rule 60118.
- Failed logons using Rule 60122.

Three controlled failed-login attempts generated three corresponding alerts.

### 4.2 User Account Activity

User account modification activity was monitored using Windows Event ID 4738.

Local group membership changes were also tested:
- Event ID 4732 – Member added to a security-enabled local group.
- Event ID 4733 – Member removed from a security-enabled local group.

Wazuh detected the group membership change using Rule 60192.

A temporary test account was created, added to Event Log Readers, removed from the group, and subsequently deleted.

### 4.3 Windows Service Monitoring

Existing service configuration changes were monitored through Event ID 7040.

New service installations were monitored through Event ID 7045.

Wazuh's built-in Rule 61138 detected the controlled installation of a temporary Windows service.

### 4.4 Process Creation Monitoring

Windows Process Creation auditing was enabled through the local audit policy.

Event ID 4688 was generated and successfully detected by Wazuh using Rule 67027.

### 4.5 PowerShell Monitoring

PowerShell Script Block Logging was enabled through the Windows registry policy.

The Microsoft-Windows-PowerShell/Operational channel was added to the Wazuh agent configuration.

Event ID 4104 was successfully collected and detected by Wazuh using Rule 91843 during configuration testing.

## 5. Custom Detection Engineering

A custom Wazuh detection rule was developed in `local_rules.xml` to enhance Windows service installation monitoring.

**Custom rule details:**

| Property | Value |
|---|---|
| Rule ID | 100002 |
| Description | SentinelSOC: New Windows service installed |
| Severity | Level 10 |
| Parent Rule | 61138 |
| Detection Event | Windows Event ID 7045 |

The custom rule uses Wazuh's built-in service installation rule as its parent.

This demonstrates how existing SIEM detection capabilities can be extended with organisation-specific detection logic.

### Validation

A controlled Windows service installation generated Event ID 7045.

Wazuh first detected the event using built-in Rule 61138 and subsequently generated an alert using custom Rule 100002.

The expanded alert confirmed the service name, executable path, service type, startup type, endpoint and event details.

The temporary service was removed after testing.

## 6. Key Findings

- Windows authentication events were successfully monitored.
- User account and local group membership changes generated detectable events.
- Windows service configuration changes and installations were monitored.
- Process creation auditing was successfully configured.
- PowerShell script block monitoring was integrated with Wazuh.
- A custom Level 10 detection rule was developed and validated.
- Controlled testing demonstrated the complete event collection and alert generation workflow.

## 7. Limitations and Considerations

- The monitoring environment uses a single Windows endpoint.
- Controlled tests demonstrate detection behaviour but do not establish detection effectiveness against every real-world attack technique.
- Individual failed-login alerts do not, by themselves, establish a brute-force attack.
- Windows 11 22H2 on this endpoint has reached end of support; this limitation is documented as part of the lab environment.
- Wazuh Cloud is being used under a time-limited trial.

## 8. Evidence

Screenshots and supporting evidence are maintained in the `evidence/` directory.

Evidence includes:
- Authentication monitoring alerts.
- User account and group membership changes.
- Windows service configuration and installation events.
- Process creation detection.
- PowerShell monitoring.
- Custom service installation detection and investigation.

## 9. Phase Outcome

Phase 3 established a functional Windows security event monitoring environment using Wazuh Cloud.

The endpoint successfully generated and forwarded security events, Wazuh detected relevant activity through built-in rules, and a custom detection rule was implemented and validated.

The project is now ready for the next phase: Alert Triage and Investigation.

