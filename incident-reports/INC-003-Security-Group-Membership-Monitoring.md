# INC-003 — Security Group Membership Change Monitoring

## 1. Incident Overview

- **Organization:** APEX Corporation (Simulated Environment)
- **Incident ID:** INC-003
- **Incident Date:** December 9, 2026
- **Incident Category:** Identity and Access Management
- **Severity:** Low — Authorized Security Test
- **Status:** Closed — Security Control Validated
- **Affected System:** APEX-DC01
- **Domain:** ad.apex.test
- **Affected Account:** APEX\ejohnson
- **Security Group:** GG-Privileged-Access-Test

## 2. Incident Description

During a controlled identity security assessment, a temporary global security group was created to simulate security-sensitive group membership changes.

A test user account was added to the security group and subsequently removed to validate Active Directory access provisioning, access revocation, and security auditing capabilities.

The temporary group was not assigned administrative privileges or access to sensitive resources.

## 3. Evidence and Investigation

### Event ID 4728 — Member Added to a Security-Enabled Global Group

- **Affected Account:** ejohnson
- **Security Group:** GG-Privileged-Access-Test
- **Audit Result:** Success
- **Activity:** Security group membership addition
- **Validation Result:** Passed

### Event ID 4729 — Member Removed from a Security-Enabled Global Group

- **Affected Account:** ejohnson
- **Security Group:** GG-Privileged-Access-Test
- **Audit Result:** Success
- **Activity:** Security group membership removal
- **Validation Result:** Passed

Windows Event Viewer was used to identify and verify both security group membership events.

The investigation confirmed that Active Directory recorded the tested access provisioning and revocation activities.

## 4. Risk Assessment

Unauthorized security group membership changes could potentially result in:

- Unauthorized access to sensitive information
- Privilege escalation
- Excessive user permissions
- Insider threats
- Violations of segregation of duties
- Regulatory and compliance deficiencies

In this controlled scenario, no actual administrative privileges were granted, and no unauthorized access occurred.

## 5. Security Controls Validated

- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Security Group Management Auditing
- Access Provisioning Monitoring
- Access Revocation Monitoring
- Security Event Investigation
- Audit Trail Management

## 6. Incident Response and Cleanup

- Created a temporary global security group.
- Added the designated test user to the group.
- Verified Event ID 4728 in Windows Security logs.
- Removed the test user from the group.
- Verified Event ID 4729 in Windows Security logs.
- Deleted the temporary security group after testing.
- Verified that Security Group Management auditing remained enabled.

## 7. Recommendations

- Monitor security group membership changes continuously.
- Configure SIEM alerts for additions to sensitive or privileged security groups.
- Require documented approval for privileged access requests.
- Conduct periodic user access and group membership reviews.
- Revoke unnecessary access promptly.
- Maintain audit evidence of access provisioning and revocation.
- Integrate access revocation into employee offboarding procedures.

## 8. Compliance Relevance

The tested controls support security and compliance objectives associated with:

- NIST SP 800-53 AC-2 — Account Management
- NIST SP 800-53 AC-6 — Least Privilege
- NIST SP 800-53 AU-2 — Event Logging
- NIST SP 800-53 AU-6 — Audit Record Review, Analysis, and Reporting
- SOC 2 CC6 — Logical and Physical Access Controls
- SOC 2 CC7 — System Operations

These mappings demonstrate control relevance and do not represent formal compliance certification.

## 9. Conclusion

The controlled security assessment successfully demonstrated Active Directory's ability to record security group membership additions and removals.

The results highlight the importance of identity security monitoring, access governance, and maintaining traceable audit records.

Both membership monitoring tests passed, and the temporary security group was removed after testing.

## 10. Environment Disclaimer

This report documents a controlled cybersecurity simulation conducted in an isolated Active Directory laboratory. All organizational information and user accounts are fictional. No production systems were affected.