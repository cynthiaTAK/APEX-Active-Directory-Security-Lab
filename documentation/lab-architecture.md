# Lab architecture

## Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Guest | Windows Server 2025 Standard Evaluation |
| Domain controller | APEX-DC01.ad.apex.test |
| IPv4 | 192.168.100.10 |
| Domain / forest | ad.apex.test |
| NetBIOS | APEX |
| Resource | C:\APEX-Data\Finance |
| SMB share | `\\APEX-DC01.ad.apex.test\Finance` |

## Logical design

```text
APEX-DC01 (AD DS, DNS, Group Policy, Security log)
└── ad.apex.test
    └── APEX-Corp
        ├── Finance
        ├── HR
        ├── IT
        ├── Security
        └── Security-Groups
```

Finance access follows AGDLP: mbrown → GG-Finance-Users → DL-Finance-Read → resource permissions. HR account ejohnson belongs to GG-HR-Users. James Carter is shown in GG-IT-Users.

## Security boundaries

This is a single-server educational environment using fictional identities and data. Hosting a file share on a domain controller is a lab simplification; production should use a separate file server. Network access tests were performed using alternate network credentials rather than granting standard users interactive logon rights on the DC. No separate client or centralized SIEM is demonstrated by the selected evidence.

## Evidence

[OU structure](../screenshots/01-ad-organizational-structure.png) · [Group nesting](../screenshots/03-agdlp-group-nesting.png) · [DNS validation](../screenshots/25-dns-health-validation.png)
