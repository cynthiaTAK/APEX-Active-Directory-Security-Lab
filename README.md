
# APEX Active Directory & Identity Security Lab

![Active Directory](https://img.shields.io/badge/Active%20Directory-IAM-blue)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2025-blue)
![Security Operations](https://img.shields.io/badge/Security-SOC-darkgreen)
![GRC](https://img.shields.io/badge/Compliance-GRC-orange)
![Environment](https://img.shields.io/badge/Environment-Virtual%20Lab-lightgrey)

## Project Overview

The APEX Active Directory & Identity Security Lab is a hands-on enterprise security simulation designed to demonstrate identity and access management (IAM), Active Directory administration, security monitoring, incident investigation, access governance, and IT compliance.

The project simulates a fictional organization with multiple business departments, centralized identity management, role-based access controls, security policies, and Windows security auditing.

The objective is to implement, test, investigate, and document preventive and detective security controls within an isolated enterprise laboratory.

## Project Highlights

- Enterprise-style Active Directory infrastructure
- Departmental identity and access management
- Role-based access control using the AGDLP model
- Group Policy and password policy hardening
- Advanced Windows security auditing
- Three documented security incident investigations
- 25 security implementation and validation screenshots
- NIST SP 800-53 and SOC 2 conceptual control mapping

## Project Objectives

- Deploy and configure Active Directory Domain Services.
- Implement centralized user and security group management.
- Configure organizational units and departmental access segregation.
- Enforce role-based access control and least privilege.
- Configure Group Policy and account lockout controls.
- Implement advanced Windows security auditing.
- Investigate unauthorized resource access attempts.
- Analyze authentication failures and account lockout events.
- Monitor security group membership changes.
- Document security findings and remediation recommendations.
- Map technical security controls to recognized compliance frameworks.

## Lab Environment

| Component | Configuration |
|---|---|
| Organization | APEX Corporation (Fictional) |
| Virtualization | Oracle VirtualBox |
| Operating System | Windows Server 2025 Standard Evaluation |
| Domain Controller | APEX-DC01 |
| Active Directory Domain | ad.apex.test |
| NetBIOS Domain | APEX |
| Domain Controller IP | 192.168.100.10 |
| Network | Isolated Virtual Lab |
| Identity Platform | Active Directory Domain Services |
| Security Monitoring | Windows Event Viewer |
| Policy Management | Group Policy Management |
| Access Controls | NTFS and Network Share Permissions |
| Administration Tools | ADUC, Command Prompt, GPMC, Auditpol |

## Logical Architecture

```text
APEX Corporation
       |
    APEX-DC01
       |
Active Directory Domain: ad.apex.test
       |
    APEX-Corp
       |
       +-- Finance
       +-- HR
       +-- IT
       +-- Security
       +-- Security-Groups
```

## Identity and Access Management

The laboratory implements centralized identity management using Active Directory users, organizational units, and security groups.

Key identity security capabilities include:

- User account administration
- Security group management
- Departmental access segregation
- Group-based resource permissions
- Access provisioning and revocation monitoring
- Account lockout and recovery testing
- Principle of least privilege

## Role-Based Access Control

Departmental resource access was implemented using the AGDLP access control model:

**Accounts → Global Groups → Domain Local Groups → Permissions**

```text
Finance User Account
         |
GG-Finance-Users
         |
DL-Finance-Read
         |
NTFS and Share Permissions
         |
Restricted Finance Resource
```

A restricted Finance network share was configured to validate authorized access, unauthorized access prevention, and read-only permission enforcement.

### Access Control Validation

| Test Scenario | Expected Result | Observed Result |
|---|---|---|
| Finance user reads Finance file | Access granted | Passed |
| HR user accesses Finance share | Access denied | Passed |
| Finance user attempts to write a file | Access denied | Passed |
| Administrator reads audited file | Activity recorded | Passed |

These tests demonstrate the effectiveness of group-based access enforcement, departmental segregation, and least privilege within the laboratory.

## Account Security Policies

| Security Control | Configured Value |
|---|---|
| Minimum Password Length | 15 characters |
| Password History | 24 passwords |
| Password Complexity | Enabled |
| Minimum Password Age | 1 day |
| Maximum Password Age | Unlimited |
| Reversible Encryption | Disabled |
| Account Lockout Threshold | 5 unsuccessful attempts |
| Account Lockout Duration | 15 minutes |
| Account Lockout Observation Window | 15 minutes |

Controlled authentication testing demonstrated that repeated incorrect password attempts triggered the configured account lockout control.

Password policy settings are laboratory configurations and should be evaluated against organizational requirements before production implementation.

### Security Policy Evidence

- [Password Policy Hardening](screenshots/14-password-policy-hardening.png)
- [Domain Security Policy Verification](screenshots/15-domain-security-policy-verification.png)
- [Account Lockout Event 4740](screenshots/23-event-4740-account-lockout.png)

## Advanced Security Auditing

Advanced Windows audit policies were configured and validated to support security monitoring and investigation.

| Audit Subcategory | Configuration |
|---|---|
| Credential Validation | Success and Failure |
| Kerberos Authentication Service | Success and Failure |
| User Account Management | Success and Failure |
| Security Group Management | Success |
| Directory Service Access | Success and Failure |
| Directory Service Changes | Success |
| Logon | Success and Failure |
| Account Lockout | Failure |
| Special Logon | Success |
| Group Membership | Success |
| File System | Success and Failure |
| File Share | Success and Failure |
| Detailed File Share | Success and Failure |
| Audit Policy Change | Success and Failure |

### Audit Policy Evidence

- [Advanced Audit Policy Enforcement](screenshots/16-advanced-audit-policy-enforcement.png)
- [Domain Controller Logon Restrictions](screenshots/17-domain-controller-logon-restrictions.png)
- [File Auditing Configuration](screenshots/18-file-auditing-configuration.png)
- [Audit Policy Validation](screenshots/24-audit-policy-validation.png)

## Security Event Investigation

Windows security events were analyzed to investigate authentication activity, resource access, and security group membership changes.

| Event ID | Description | Validation |
|---|---|---|
| 4656 | Object handle requested | Observed |
| 4663 | Attempt to access an object | Verified |
| 4728 | Member added to a global security group | Reported in INC-003 |
| 4729 | Member removed from a global security group | Reported in INC-003 |
| 4740 | User account locked out | Verified |
| 4771 | Kerberos pre-authentication failed | Verified |
| 5140 | Network share accessed | Observed |
| 5145 | Detailed network share access check | Verified |

### Unauthorized Access Investigation

The following evidence demonstrates the investigation of a denied network share access request using Windows Security Event ID 5145.

![Unauthorized Access Investigation](screenshots/22-event-5145-access-denied.png)

### File Access Investigation

Windows Security Event ID 4663 was analyzed to identify the accessed resource, associated process, and responsible account.

- [File Identification](screenshots/19-event-4663-file-identification.png)
- [Process Investigation](screenshots/20-event-4663-process-investigation.png)
- [User Identification](screenshots/21-event-4663-user-identification.png)

### Account Lockout Investigation

Windows Security Event ID 4740 was used to investigate account lockout activity following repeated unsuccessful authentication attempts.

![Account Lockout Investigation](screenshots/23-event-4740-account-lockout.png)

## Security Incident Reports

Three simulated security investigations were documented using structured incident reporting, evidence analysis, risk assessment, control validation, and remediation recommendations.

| Incident ID | Investigation | Status |
|---|---|---|
| INC-001 | [Unauthorized Finance Folder Access](incident-reports/INC-001-Unauthorized-Finance-Access.md) | Closed |
| INC-002 | [Authentication Failures and Account Lockout](incident-reports/INC-002-Authentication-Failure-and-Account-Lockout.md) | Closed |
| INC-003 | [Security Group Membership Monitoring](incident-reports/INC-003-Security-Group-Membership-Monitoring.md) | Closed |

Each investigation addresses a simulated security scenario within the isolated laboratory.

## Governance, Risk, and Compliance

The laboratory demonstrates security control concepts relevant to recognized cybersecurity and compliance frameworks.

| Security Control | NIST SP 800-53 | SOC 2 |
|---|---|---|
| Account Management | AC-2 | CC6 |
| Access Enforcement | AC-3 | CC6 |
| Least Privilege | AC-6 | CC6 |
| Unsuccessful Logon Attempts | AC-7 | CC6 |
| Event Logging | AU-2 | CC7 |
| Audit Record Review | AU-6 | CC7 |
| Incident Handling | IR-4 | CC7 |

These mappings demonstrate conceptual control alignment and do not constitute formal compliance certification or an independent audit.

The project also demonstrates practical concepts relevant to IT general controls (ITGCs), logical access management, audit readiness, evidence collection, and security control testing.

## Technical Documentation

| Document | Description |
|---|---|
| [Lab Architecture](documentation/lab-architecture.md) | Laboratory infrastructure and Active Directory design |
| [Access Control Matrix](documentation/access-control-matrix.md) | Departmental permissions and access control relationships |
| [Security Controls Validation](documentation/security-controls-validation.md) | Security control implementation and testing |
| [Evidence Index](documentation/evidence-index.md) | Organized security implementation and investigation evidence |

## Repository Structure

```text
APEX-Active-Directory-Security-Lab/
|
+-- README.md
|
+-- documentation/
|   +-- lab-architecture.md
|   +-- access-control-matrix.md
|   +-- security-controls-validation.md
|   +-- evidence-index.md
|
+-- incident-reports/
|   +-- INC-001-Unauthorized-Finance-Access.md
|   +-- INC-002-Authentication-Failure-and-Account-Lockout.md
|   +-- INC-003-Security-Group-Membership-Monitoring.md
|
+-- screenshots/
    +-- 25 implementation and validation screenshots
```

## Skills Demonstrated

### Identity and Access Management

- Active Directory Domain Services (AD DS)
- User and security group administration
- Organizational unit management
- Role-based access control (RBAC)
- AGDLP permission model
- Least privilege enforcement
- Access provisioning and revocation
- Group Policy management

### Security Operations

- Windows security event analysis
- Authentication failure investigation
- Unauthorized access detection
- Security event correlation
- Incident investigation and documentation
- Security control validation
- Account lockout monitoring

### Governance, Risk, and Compliance

- IT general controls (ITGCs)
- Logical access controls
- Audit evidence collection
- Risk assessment
- Security control testing
- NIST and SOC 2 control mapping
- Remediation recommendations
- Access governance

### Infrastructure Security

- Windows Server administration
- NTFS permissions
- Network share security
- DNS and domain controller diagnostics
- Virtualization
- Enterprise directory services
- Security configuration hardening

## Lessons Learned

- Group-based permissions simplify access administration.
- Least privilege reduces unnecessary access to sensitive resources.
- Advanced audit policies improve security visibility.
- Correlating security events supports effective incident investigations.
- Access provisioning and revocation should be monitored and documented.
- Technical security controls support broader governance and compliance objectives.
- Security testing should include both authorized and unauthorized access scenarios.
- Security control effectiveness should be supported by documented evidence.

## Future Enhancements

- [ ] SIEM integration with Microsoft Sentinel or Splunk
- [ ] Automated security event alerting
- [ ] Dedicated Windows client and file server virtual machines
- [ ] PowerShell-based identity administration
- [ ] Automated user access reviews
- [ ] Microsoft Entra ID integration

## Scope and Limitations

This project was conducted in an isolated laboratory rather than a production environment. The domain controller also hosted the Finance share for demonstration purposes.

Security group membership monitoring was performed using a temporary group without actual administrative privileges.

Account lockout enforcement was verified. A subsequent network access test succeeded, although the precise account recovery mechanism was not independently verified.

Domain controller discovery and several infrastructure health checks succeeded. However, a SystemLog diagnostic identified a DNS registration error that requires further investigation. Complete domain controller health is therefore not claimed.

## Related Cybersecurity Projects

- [APEX SOC Lab](https://github.com/cynthiaTAK/APEX-SOC-Lab) — Linux security monitoring, authentication log analysis, incident investigation, and defensive security controls.

## Disclaimer

All organizational information, simulated user accounts, financial records, and security incidents in this project are fictional and were created exclusively for educational and professional development purposes.

## Author

**Cynthia Ayako Kenfack**

Master of Science in Cybersecurity and Information Assurance

**Certifications:**

- CompTIA CySA+
- CompTIA PenTest+
- ISC2 Certified in Cybersecurity (CC)

**GitHub:** [cynthiaTAK](https://github.com/cynthiaTAK)
