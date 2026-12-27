# Windows Login Investigation

A hands-on SOC portfolio project focused on investigating Windows authentication activity and identifying suspicious login behavior using Windows Security Event Logs.

## Objectives

- Identify successful and failed login attempts.
- Analyze account names, timestamps, logon types and source information.
- Identify suspicious authentication patterns.
- Document investigation findings.

## Tools Used

- Windows Event Viewer
- Windows Security Event Logs
- PowerShell
- Windows 11

## Windows Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Explicit credential usage |
| 4634 | Account logoff |
| 4672 | Special privileges assigned |

## Investigation Methodology

1. Collect Windows Security Event Logs.
2. Filter authentication-related Event IDs.
3. Examine account names, timestamps and source addresses.
4. Identify repeated failures and unusual login patterns.
5. Correlate related events.
6. Document findings and remediation recommendations.

## Investigation and Evidence

Prioritize Event ID 4625 for failed authentication, then correlate nearby successful logons (4624), explicit credential use (4648), and source context. A single failure is not evidence of brute force; establish repetition, account scope, and time window before escalating. Record event timestamps, account names, source information, and supporting log excerpts in the incident report.

## MITRE ATT&CK

- **T1110 – Brute Force:** Investigation of repeated authentication failures.
- **T1078 – Valid Accounts:** Investigation of suspicious successful logins.

These mappings represent investigation scenarios, not confirmed attacks.

## Recommended Remediation

- Review suspicious authentication attempts.
- Investigate repeated login failures.
- Enable MFA where appropriate.
- Apply account lockout policies.
- Escalate confirmed suspicious activity.

## Author

[GitHub Profile](https://github.com/bhanutejabatchu)
