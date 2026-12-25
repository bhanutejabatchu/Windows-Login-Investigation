# Windows Login Investigation

**Incident ID:** SOC-INC-001  
**Investigation date:** 25 December 2026  
**Analyst role:** SOC Analyst L1  
**Severity:** Informational  
**Status:** Closed — Controlled lab activity  
**Data source:** Windows Security Event Log

## 1. Trigger

Two failed authentication events were identified while investigating a controlled Windows login test using the local account `SOC-LabUser`.

## 2. Evidence

The following Windows Security events were collected:

| Event ID | Description | Count |
|---|---|---|
| 4624 | Successful logon | 1 |
| 4625 | Failed logon | 2 |

Evidence files:

- SOC-LabUser-Successful-Login.csv
- SOC-LabUser-Failed-Login.csv
- Authentication-Timeline.csv
- Three supporting screenshots

## 3. Investigation

Windows Security Event Logs were collected and analyzed using PowerShell.

The authentication timeline was:

| Timestamp | Event ID | Result |
|---|---|---|
| 25-12-2026 10:27:58 | 4624 | Successful |
| 25-12-2026 10:40:01 | 4625 | Failed |
| 25-12-2026 10:40:49 | 4625 | Failed |

The following attributes were examined:

- **Target account:** SOC-LabUser
- **Logon type:** 2 (Interactive)
- **Source IP:** ::1 (IPv6 loopback)
- **Status:** 0xC000006D (Logon failure)
- **Substatus:** 0xC000006A (Incorrect password)
- **Caller process:** svchost.exe
- **Authentication package:** Negotiate

All three events originated from the local system and targeted the same test account.

The two failed attempts were consistent with intentionally entering incorrect credentials during the lab exercise.

## 4. Conclusion

The investigated activity was consistent with a controlled local authentication test.

No external source was identified in the analyzed events. The two failed attempts do not independently indicate brute-force activity or unauthorized access.

**Final disposition:** Benign lab activity.

## 5. Recommendations

- Monitor Event ID 4625 for repeated authentication failures.
- Correlate failed attempts by account, source address and time window.
- Investigate unexpected successful logins following repeated failures.
- Configure appropriate account lockout policies.
- Enable authentication monitoring through a SIEM.
- Preserve relevant logs for future investigations.

## 6. Skills demonstrated

- Windows Event Log analysis
- PowerShell event collection
- Authentication failure investigation
- Event ID 4624 and 4625 analysis
- Event correlation and timeline creation
- Evidence collection and incident documentation

## 7. Evidence handling

Sensitive account identifiers, hostnames and SIDs should be anonymized before public publication.

The original evidence should be retained privately for verification.
