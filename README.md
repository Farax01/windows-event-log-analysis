**Windows Event Log Security Analysis**
Overview

This project demonstrates how Windows Event Logs can be used to detect suspicious activity such as failed login attempts, account creation, and process execution.

Using Windows Event Viewer and PowerShell, several system activities were simulated and analyzed to understand how security analysts investigate logs during incident response.

**Project Goals**

Understand how Windows Event Logs work

Identify important security Event IDs

Simulate system activity that generates logs

Analyze logs to detect suspicious behavior

**Tools Used**

Windows 10

Event Viewer

PowerShell

Local User Manager

**Key Security Event IDs**
Event ID	Description
4624	Successful login
4625	Failed login attempt
4688	Process creation
4720	User account created
1102	Security log cleared

**Experiments Performed**
**1. Failed Login Detection**

Attempted multiple failed logins

Checked Security logs in Event Viewer

Identified Event ID 4625

Result: Repeated failed logins may indicate a brute-force attack attempt.

**2. Successful Login**

Event ID observed: 4624

It showed a successful authentication into the system.

**3. Process Execution Monitoring**

Opened Command Prompt.

Event ID detected: 4688

This log shows when a program starts running on the system.

**Security Insights**

This analysis demonstrates how Windows logs can help detect:

- Brute force login attempts

- Unauthorized account creation

- Suspicious program execution

- Log tampering

These logs are commonly ingested into SIEM tools like:

- Splunk

- Elastic SIEM

- Wazuh

**Future Improvements I Intend To Do**

- Automate detection using PowerShell scripts

- Integrate logs into a SIEM platform

- Create alerts for suspicious Event IDs
