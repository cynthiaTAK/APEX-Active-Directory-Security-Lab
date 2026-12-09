# INC-002 — Authentication Failures and Account Lockout

## 1. Incident Overview

- **Organization:** APEX Corporation (Simulated Environment)
- **Incident ID:** INC-002
- **Incident Date:** December 7, 2026
- **Incident Category:** Suspicious Authentication Activity
- **Severity:** Medium
- **Status:** Closed — Security Control Validated
- **Affected System:** APEX-DC01
- **Domain:** ad.apex.test
- **Affected Account:** APEX\ejohnson

## 2. Incident Description

During a controlled security assessment, multiple unsuccessful authentication attempts were performed against an Active Directory user account to simulate password-guessing activity.

The configured account lockout policy automatically locked the affected account after repeated unsuccessful authentication attempts.

Windows Security event logs recorded the authentication failures and subsequent account lockout.

## 3. Evidence and Investigation

### Event ID 4771 — Kerberos Pre-Authentication Failed

- **Event Time:** 5:02:02 AM
- **Affected Account:** ejohnson
- **Audit Result:** Failure
- **Failure Code:** 0x18
- **Interpretation:** Invalid Kerberos pre-authentication information, consistent with an incorrect password.

### Event ID 4740 — User Account Locked Out

- **Event Time:** 5:02:22 AM
- **Affected Account:** ejohnson
- **Caller Computer:** APEX-DC01
- **Audit Result:** Success
- **Interpretation:** The account lockout event was successfully recorded.

### Event Correlation

The recorded Kerberos authentication failure preceded the account lockout by 20 seconds.

The correlation of these events demonstrated how Windows Security logs can support authentication incident investigations.

## 4. Account Lockout Policy

| Security Control | Configured Value |
|---|---|
| Account Lockout Threshold | 5 unsuccessful attempts |
| Account Lockout Duration | 15 minutes |
| Account Lockout Observation Window | 15 minutes |

## 5. Risk Assessment

Repeated unsuccessful authentication attempts may indicate:

- Brute-force attacks
- Password-guessing activity
- Unauthorized account access attempts
- Incorrect or outdated credentials
- Potential account compromise attempts

Successful unauthorized authentication could expose sensitive organizational resources and enable further malicious activity.

In this simulated scenario, the account lockout control operated as expected.

## 6. Incident Response and Recovery

- Identified the affected user account.
- Investigated authentication failures using Windows Event Viewer.
- Correlated Event IDs 4771 and 4740.
- Validated the configured account lockout policy.
- Checked the account's lockout status.
- Performed a subsequent network access test using valid credentials.

The network access test succeeded. However, the exact account unlock mechanism and corresponding successful authentication event were not independently verified.

## 7. Security Controls Validated

- Active Directory Account Lockout Policy
- Kerberos Authentication Auditing
- Authentication Failure Monitoring
- User Account Management
- Security Event Correlation
- Incident Investigation

## 8. Recommendations

- Continuously monitor authentication failures and account lockout events.
- Configure SIEM alerts for repeated unsuccessful authentication attempts.
- Investigate unusual authentication sources and patterns.
- Implement multifactor authentication where supported.
- Conduct periodic password and account lockout policy reviews.
- Establish documented account recovery and identity verification procedures.

## 9. Conclusion

The controlled security assessment demonstrated that Active Directory successfully detected and recorded authentication failures and enforced the configured account lockout policy.

The tested controls supported the prevention, detection, and investigation of suspicious authentication activity.

## 10. Environment Disclaimer

This report documents a controlled cybersecurity simulation performed in an isolated Active Directory laboratory. All organizational information and user accounts are fictional. No production systems or real user accounts were affected.