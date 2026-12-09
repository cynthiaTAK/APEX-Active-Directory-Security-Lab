# Access control matrix

## Finance resource permissions

| Principal | NTFS | SMB share |
|---|---|---|
| Administrators | Full control | Listed; full control configured in lab |
| SYSTEM | Full control | Not separately listed |
| DL-Finance-Read | Read and execute | Read |
| Broad Users group | Removed | Not listed |

## Test results

| Identity | Test | Expected | Observed |
|---|---|---|---|
| mbrown (Finance) | Read report | Allow | Pass |
| mbrown (Finance) | Create Write-Test.txt | Deny | Pass |
| ejohnson (HR) | List Finance share | Deny | Pass |
| Administrator | Read report locally | Allow and audit | Pass; 4663 |

Effective Access screenshots identify both Finance and HR accounts. Command screenshots demonstrate the access outcomes but do not independently show the alternate network identity; correlate with account membership and event records.

## Remediation

Removed broad Users and CREATOR OWNER entries from the Finance folder, retained Administrators and SYSTEM, and assigned resource permissions to DL-Finance-Read. Verified folder and file ACLs with icacls. The Everyone auditing entry is a SACL, not a grant of access.

## Evidence

[Before](../screenshots/05-ntfs-before-remediation.png) · [After](../screenshots/06-ntfs-after-remediation.png) · [ACL verification](../screenshots/07-ntfs-permissions-verification.png) · [Finance effective access](../screenshots/08-finance-effective-access.png) · [HR effective access](../screenshots/09-hr-effective-access-denied.png) · [SMB permissions](../screenshots/10-smb-share-permissions.png) · [Read/write test](../screenshots/11-finance-read-only-enforcement.png) · [Denied network access](../screenshots/12-unauthorized-network-access-denied.png)
