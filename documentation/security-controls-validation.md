# Security controls validation

| Control | Validation | Result |
|---|---|---|
| Role-based access | Nested groups and ACLs | Pass |
| Least privilege | Finance read allowed, write denied; HR access denied | Pass |
| Password policy | 15 characters, history 24, complexity enabled, reversible encryption disabled, minimum age 1 day, maximum age unlimited | Configuration verified |
| Lockout policy | 5 attempts, 15-minute duration and observation window; event 4740 | Pass |
| GPO backup | Default Domain Policy backup succeeded | Pass |
| Advanced audit policy | Subcategory override enabled; file system, file share and detailed file share success/failure | Pass |
| File access logging | Event 4663, Administrator, Notepad, ReadData | Pass |
| Denied share access logging | Event 5145, access rights not granted | Pass |
| DC connectivity, advertising, services, SYSVOL | Individual diagnostic outputs | Pass in earlier tests |
| DNS | Dedicated DNS diagnostic | Pass |
| SystemLog diagnostic | Earlier dynamic DNS registration error | Exception; not established as resolved |
| Security group membership monitoring | Separate incident report exists | Review report and event evidence before marking independently verified |

## Evidence limitations and recommendations

The selected 4740 screenshot confirms a lockout but does not display the locked account name. The selected 5145 screenshot confirms denied rights but does not display the subject or share name. Event 4771 was investigated during the lab but is not included in the selected 25 images. A successful DNS test does not establish that all SystemLog errors were resolved. Review the earlier error and rerun diagnostics before claiming full DC health.

The broad Finance SACL is suitable for generating lab evidence; scope production auditing to relevant identities and actions. Unlimited password age is a deliberate lab setting, not a claim of universal policy compliance. All investigations are simulated, not actual production incidents.

## Illustrative control mapping

NIST SP 800-53: AC-2 account management; AC-3 access enforcement; AC-6 least privilege; AC-7 unsuccessful logon attempts; AU-2 event logging; AU-6 audit review. This is not a formal compliance assessment.

## Evidence

[Password policy](../screenshots/14-password-policy-hardening.png) · [Effective policy](../screenshots/15-domain-security-policy-verification.png) · [Audit settings](../screenshots/24-audit-policy-validation.png) · [Lockout](../screenshots/23-event-4740-account-lockout.png) · [DNS](../screenshots/25-dns-health-validation.png)
