# Active Directory User Access Review & Remediation Lab

Reviewed three simulated access issues in a Windows Active Directory lab. Compared current access with an approved baseline, corrected each discrepancy, and verified the outcomes from a domain-joined Windows client.

This project builds on the [Active Directory Identity & Access Management Lab](https://github.com/TEKKKKK/active-directory-iam-lab), where I configured 15 fictional employee accounts and group-based SMB access for HR, Finance, and IT.

## Environment and Review Criteria

- **DC01** — Windows Server 2025 with Active Directory Domain Services and departmental SMB shares
- **CLIENT01** — Domain-joined Windows 11 Enterprise client
- **Tools** — PowerShell, Active Directory, and Windows File Explorer
- **Review criteria** — Active employees should belong to their approved department group. Former employees should have disabled accounts and no department group memberships.

I used the [baseline account and group inventory](P2-01-Access-Review-Baseline.png) as the comparison point. Each discrepancy was deliberately introduced in the lab for testing.

## Audit Results

| ID | Expected state | Finding | Remediation | Verification |
|---|---|---|---|---|
| **AR-01 · Access retained after transfer** | Emma Wilson should have Finance access only. | Emma retained `GG_HR_Users` after transferring to Finance and could view the HR share. | Removed her HR group membership and retained her Finance membership. | After a fresh sign-in, HR access was denied and Finance access still worked. |
| **AR-02 · Approved access missing** | Olivia Brown should have HR access through `GG_HR_Users`. | Olivia was missing HR group membership and could not open the HR share. | Restored her membership in `GG_HR_Users`. | After a fresh sign-in, Olivia could open the HR share again. |
| **AR-03 · Former employee account active** | Liam Carter’s account should be disabled. | Active Directory reported `Enabled: True` for the simulated former employee. | Disabled the account in Active Directory. | Active Directory reported `Enabled: False`, and CLIENT01 blocked a new sign-in attempt. |

## Evidence

| Case | Before remediation | After remediation |
|---|---|---|
| **AR-01 · Emma** | [Extra HR group membership](P2-02-Emma-Stale-HR-Membership.png) · [HR access observed](P2-03-Emma-HR-Access-Before-Fix.png) | [HR access denied](P2-04-Emma-HR-Access-After-Fix.png) · [Finance access retained](P2-05-Emma-Finance-Access-Retained.png) |
| **AR-02 · Olivia** | [Approved HR access at baseline](P2-06-Olivia-HR-Access-Baseline.png) · [Access denied after group removal](P2-07-Olivia-HR-Access-Missing.png) | [HR access restored](P2-08-Olivia-HR-Access-Restored.png) |
| **AR-03 · Liam** | [Account active](P2-09-Liam-Leaver-Account-Active.png) | [Account disabled in AD](P2-10-Liam-Leaver-Account-Disabled.png) · [Test account identity](P2-11a-Liam-SignIn-Identity.png) · [Sign-in blocked](P2-11b-Liam-SignIn-Blocked.png) |

## Test Scope

The review covered three simulated findings and representative client tests. The offboarding test verified a new online sign-in after account deactivation. Existing sessions and cached offline sign-in were outside the test scope.
