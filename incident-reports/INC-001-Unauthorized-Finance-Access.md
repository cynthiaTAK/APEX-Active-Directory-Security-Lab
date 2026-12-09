# INC-001 — Unauthorized Finance Folder Access

## 1. Incident Overview

- **Organization:** APEX Corporation (Simulated Environment)
- **Incident ID:** INC-001
- **Incident Date:** December 7, 2026
- **Incident Category:** Unauthorized Access Attempt
- **Severity:** Medium
- **Status:** Closed — Security Control Validated
- **Affected System:** APEX-DC01
- **Domain:** ad.apex.test

## 2. Incident Description

During a controlled security assessment, an HR user account (APEX\ejohnson) attempted to access a restricted Finance network share without the required authorization.

The access attempt was denied by the configured access controls and recorded in the Windows Security event log.

## 3. Evidence and Investigation

- **Event ID:** 5145
- **Event Category:** Detailed File Share
- **Audit Result:** Failure
- **Account:** APEX\ejohnson
- **Target Share:** Finance
- **Target Directory:** C:\APEX-Data\Finance
- **Event Time:** 1:24:30 AM

Windows Event Viewer was used to investigate the failed access attempt, identify the affected account, examine the requested access rights, and confirm that unauthorized access was prevented.

## 4. Risk Assessment

Unauthorized access to confidential financial information could result in data exposure, privacy violations, regulatory noncompliance, and reputational damage.

In this controlled scenario, the configured security controls prevented unauthorized access.

## 5. Security Controls Validated

- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Active Directory Security Groups
- NTFS Permissions
- Network Share Permissions
- Advanced Security Auditing
- Departmental Access Segregation

## 6. Response and Recommendations

- Verified the user's identity and departmental group membership.
- Reviewed the Windows Security event log.
- Confirmed that unauthorized access was denied.
- Recommended periodic user access reviews.
- Recommended continuous monitoring of failed access attempts.
- Recommended escalation of repeated or suspicious unauthorized access attempts.

## 7. Conclusion

The controlled security test successfully demonstrated that unauthorized departmental access was prevented and recorded through Windows security auditing.

No unauthorized disclosure was observed during the test. The tested preventive and detective controls operated as expected.

## 8. Environment Disclaimer

This incident report documents a simulated security scenario conducted in an isolated Active Directory laboratory. All organizational information, user accounts, and financial records are fictional.