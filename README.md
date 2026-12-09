**# APEX Active Directory \& Identity Security Lab**



\## **Project Overview**



The APEX Active Directory \& Identity Security Lab is a hands-on enterprise security simulation designed to demonstrate identity and access management (IAM), Active Directory administration, security monitoring, incident investigation, access governance, and IT compliance.



The project simulates a fictional organization with multiple business departments, centralized identity management, role-based access controls, security policies, and Windows security auditing.



The objective is to implement, test, investigate, and document preventive and detective security controls within an isolated enterprise laboratory.



\## **Project Objectives**



\- Deploy and configure an Active Directory Domain Services environment.

\- Implement centralized user and security group management.

\- Configure organizational units and departmental access segregation.

\- Enforce role-based access control and least privilege.

\- Configure Group Policy and account lockout controls.

\- Implement advanced Windows security auditing.

\- Investigate unauthorized resource access attempts.

\- Analyze authentication failures and account lockout events.

\- Monitor security group membership changes.

\- Document security findings and remediation recommendations.

\- Map technical security controls to recognized compliance frameworks.



\## Lab Environment



| Component | Configuration |

|---|---|

| Organization | APEX Corporation (Fictional) |

| Virtualization | Oracle VirtualBox |

| Operating System | Windows Server 2025 Standard Evaluation |

| Domain Controller | APEX-DC01 |

| Active Directory Domain | ad.apex.test |

| NetBIOS Domain | APEX |

| Network | Isolated Virtual Lab |

| Identity Platform | Active Directory Domain Services |

| Security Monitoring | Windows Event Viewer |

| Policy Management | Group Policy Management |

| Access Controls | NTFS and Network Share Permissions |

| Administration Tools | ADUC, Command Prompt, GPMC, Auditpol |



**## Logical Architecture**



```text

APEX Corporation

&#x20;      |

APEX-DC01

&#x20;      |

Active Directory Domain: ad.apex.test

&#x20;      |

&#x20;   APEX-Corp

&#x20;      |

&#x20;      +-- Finance

&#x20;      +-- HR

&#x20;      +-- IT

&#x20;      +-- Security

&#x20;      +-- Security-Groups

```



**## Identity and Access Management**



The laboratory implements centralized identity management using Active Directory users, organizational units, and security groups.



Key identity security capabilities include:



\- User account administration

\- Security group management

\- Departmental access segregation

\- Group-based resource permissions

\- Access provisioning and revocation monitoring

\- Account lockout and recovery testing

\- Principle of least privilege



**## Role-Based Access Control**



Departmental resource access was implemented using the AGDLP access control model:



\*\*Accounts → Global Groups → Domain Local Groups → Permissions\*\*



A restricted Finance network share was configured to validate authorized access, unauthorized access prevention, and read-only permission enforcement.



| Test Scenario | Expected Result | Observed Result |

|---|---|---|

| Finance user reads Finance file | Access granted | Passed |

| HR user accesses Finance share | Access denied | Passed |

| Finance user attempts to write a file | Access denied | Passed |

| Administrator reads audited file | Activity recorded | Passed |



**## Account Security Policies**



| Security Control | Configured Value |

|---|---|

| Account Lockout Threshold | 5 unsuccessful attempts |

| Account Lockout Duration | 15 minutes |

| Account Lockout Observation Window | 15 minutes |



Controlled authentication testing demonstrated that repeated incorrect password attempts triggered the configured account lockout control.



**## Advanced Security Auditing**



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



**## Security Event Investigation**



| Event ID | Description | Validation |

|---|---|---|

| 4656 | Object handle requested | Observed |

| 4663 | Attempt to access an object | Verified |

| 4728 | Member added to a global security group | Verified |

| 4729 | Member removed from a global security group | Verified |

| 4740 | User account locked out | Verified |

| 4771 | Kerberos pre-authentication failed | Verified |

| 5140 | Network share accessed | Observed |

| 5145 | Detailed network share access check | Verified |



**## Security Incident Reports**



Three simulated security investigations were documented using structured incident reporting, evidence analysis, risk assessment, control validation, and remediation recommendations.



| Incident ID | Investigation | Status |

|---|---|---|

| INC-001 | \[Unauthorized Finance Folder Access](incident-reports/INC-001-Unauthorized-Finance-Access.md) | Closed |

| INC-002 | \[Authentication Failures and Account Lockout](incident-reports/INC-002-Authentication-Failure-and-Account-Lockout.md) | Closed |

| INC-003 | \[Security Group Membership Monitoring](incident-reports/INC-003-Security-Group-Membership-Monitoring.md) | Closed |



**## Governance, Risk, and Compliance**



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



**## Repository Structure**



```text

APEX-Active-Directory-Security-Lab/

|

+-- README.md

+-- screenshots/

+-- documentation/

+-- incident-reports/

&#x20;   +-- INC-001-Unauthorized-Finance-Access.md

&#x20;   +-- INC-002-Authentication-Failure-and-Account-Lockout.md

&#x20;   +-- INC-003-Security-Group-Membership-Monitoring.md

```



**## Skills Demonstrated**



**### Identity and Access Management**



\- Active Directory Domain Services

\- User and security group administration

\- Role-based access control

\- Least privilege enforcement

\- Access provisioning and revocation

\- Group Policy management



**### Security Operations**



\- Windows security event analysis

\- Authentication failure investigation

\- Unauthorized access detection

\- Security event correlation

\- Incident documentation

\- Security control validation



**### Governance, Risk, and Compliance**



\- IT general controls (ITGCs)

\- Logical access controls

\- Audit evidence collection

\- Risk assessment

\- Security control testing

\- NIST and SOC 2 control mapping

\- Remediation recommendations



**### Infrastructure Security**



\- Windows Server administration

\- NTFS permissions

\- Network share security

\- Virtualization

\- Enterprise directory services



**## Lessons Learned**



\- Group-based permissions simplify access administration.

\- Least privilege reduces unnecessary access to sensitive resources.

\- Advanced audit policies improve security visibility.

\- Correlating security events supports effective incident investigations.

\- Access provisioning and revocation should be monitored and documented.

\- Technical security controls support broader governance and compliance objectives.

\- Security testing should include both authorized and unauthorized access scenarios.



\## **Future Enhancements**



\- SIEM integration with Microsoft Sentinel or Splunk

\- Automated security event alerting

\- Dedicated Windows client and file server virtual machines

\- PowerShell-based identity administration

\- Automated user access reviews

\- Microsoft Entra ID integration



\## **Scope and Limitations**



This project was conducted in an isolated laboratory rather than a production environment. The domain controller also hosted the Finance share for demonstration purposes.



Security group membership monitoring was performed using a temporary group without actual administrative privileges.



Account lockout enforcement was verified. A subsequent network access test succeeded, although the precise account recovery mechanism was not independently verified.



\## **Disclaimer**



All organizational information, user accounts, financial records, and security incidents in this project are fictional and were created exclusively for educational and professional development purposes.



\## **Author**



Cynthia Ayako Kenfack



Master of Science in Cybersecurity and Information Assurance



Certifications: CompTIA CySA+ | CompTIA PenTest+ | ISC2 Certified in Cybersecurity (CC)



GitHub: https://github.com/cynthiaTAK

