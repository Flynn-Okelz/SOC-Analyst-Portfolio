
# Phase 3 – Security Event Monitoring

## Overview

This phase focused on establishing and validating Windows security event monitoring using Wazuh Cloud.

The objective was to monitor endpoint activity, detect relevant security events, and extend existing detection capabilities through custom Wazuh rules.

## Monitoring Environment

| **Component** | **Configuration** |
|---|---|
| Endpoint | Dell Latitude E5470 |
| Operating System | Windows 11 Pro |
| SIEM Platform | Wazuh Cloud |
| Wazuh Agent | 4.14.10 |
| Agent Name | DELL-E5470-SentinelSOC |
| Event Channels | Security, System, Application |
| Additional Channel | PowerShell Operational |

## Monitoring and Detection Activities

The following Windows security activities were monitored and tested:

| **Monitoring Area** | **Event ID** | **Wazuh Detection** |
|---|---:|---|
| Successful logon | 4624 | Rule 60118 |
| Failed logon | 4625 | Rule 60122 |
| User account modification | 4738 | Rule 60110 |
| Group membership addition | 4732 | Rule 60192 |
| Group membership removal | 4733 | Rule 60192 |
| Service configuration change | 7040 | Rule 61104 |
| Service installation | 7045 | Rules 61138 (built-in), 100002 (custom) |
| Process creation | 4688 | Rule 67027 |
| PowerShell script block (registry modification activity) | 4104 | Rule 91843 |

## Custom Detection Engineering

A custom Wazuh rule was developed to enhance Windows service installation monitoring.

| **Property** | **Configuration** |
|---|---|
| Rule ID | 100002 |
| Description | SentinelSOC: New Windows service installed |
| Severity | Level 10 |
| Parent Rule | 61138 |
| Detection Event | Windows Event ID 7045 |
| Rule File | `local_rules.xml` |

The custom rule builds upon Wazuh's existing service installation detection using built-in Rule 61138.

It increases the alert severity from Level 5 to Level 10, allowing service installation events to receive greater attention during SOC monitoring.

**Validation result:** A controlled Windows service installation generated Event ID 7045. Wazuh detected the event through built-in Rule 61138 and subsequently generated a custom Level 10 alert through Rule 100002.

The expanded alert confirmed the service details and associated endpoint information. The temporary test service was removed after validation.

## Key Outcomes

- Established Windows endpoint security event monitoring.
- Demonstrated successful and failed authentication detection.
- Monitored user account and local group membership changes.
- Validated Windows service configuration and installation detection.
- Enabled and validated process creation auditing.
- Integrated PowerShell Script Block Logging with Wazuh.
- Developed and successfully tested a custom Wazuh detection rule.

## Limitations

- Monitoring was conducted on a single Windows endpoint.
- Controlled scenarios demonstrate detection functionality but do not establish effectiveness against every real-world attack.
- Individual failed-login alerts do not independently establish brute-force activity.
- The endpoint runs Windows 11 22H2, which is out of support.
- Wazuh Cloud was deployed using a time-limited trial, which was cancelled after the monitoring and validation activities were completed. Live cloud monitoring is no longer available.

## Evidence

Supporting screenshots and validation evidence are maintained in the `evidence/` directory.

Evidence covers authentication monitoring, account activity, service changes, process creation, PowerShell monitoring, and custom service installation detection.

## Phase Outcome

Phase 3 established a functional Windows security event monitoring environment using Wazuh Cloud.

Controlled endpoint activity generated security events that were successfully forwarded to Wazuh. Built-in detection rules identified relevant security activity, while a custom detection rule was implemented and successfully validated through a controlled service installation scenario.

**Next Phase:** Alert Triage and Investigation.
