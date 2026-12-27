# Active Directory Access Review and Remediation Lab

Windows gave Emma Wilson and Olivia Brown the same “Access denied” message when they tried to open the HR share. For Emma, that was the result I wanted after her transfer to Finance. For Olivia, who still worked in HR, it was the problem I needed to fix.

| Emma after I removed her old access | Olivia before I restored her access |
|---|---|
| ![Windows denies Emma access to HR after her transfer](P2-04-Emma-HR-Access-After-Fix.png) | ![Windows denies Olivia access to her own department’s share](P2-07-Olivia-HR-Access-Missing.png) |

## How I decided who should have access

I used the 15 fictional employees from my [Active Directory IAM lab](https://github.com/TEKKKKK/active-directory-iam-lab). I deliberately introduced three discrepancies, then checked each one against the employee’s role or departure status.

Before changing anything, I saved a [PowerShell inventory of accounts and department groups](P2-01-Access-Review-Baseline.png). I used `Get-ADUser` to list each account’s enabled status, department and direct membership in the HR, Finance and IT groups. The lab assignments defined what each person should have. The inventory gave me a record of what was configured.

| Case | Expected access | Discrepancy | Result after the change |
|---|---|---|---|
| AR-01 · Emma Wilson | Finance only | Could still open HR | HR denied, Finance retained |
| AR-02 · Olivia Brown | HR | Could no longer open HR | HR restored |
| AR-03 · Liam Carter | Account disabled, no department groups | Account enabled | Account disabled, new online sign-in blocked |

I made the changes on DC01, a Windows Server 2025 domain controller that also hosted the SMB shares. I tested the results on CLIENT01, a domain-joined Windows 11 workstation.

## AR-01 · Emma had access to two departments

To simulate a missed step during a transfer, I added Emma back to `GG_HR_Users` while she was in Finance. I used this query to check both groups together.

```powershell
Get-ADPrincipalGroupMembership -Identity "emma.wilson" |
    Where-Object { $_.SamAccountName -in "GG_HR_Users", "GG_Finance_Users" } |
    Format-Table SamAccountName, GroupScope -AutoSize
```

[Both groups appeared in the output](P2-02-Emma-Stale-HR-Membership.png). On CLIENT01, Emma could [open the HR share](P2-03-Emma-HR-Access-Before-Fix.png). That second check showed what the extra membership actually gave her.

I removed only `GG_HR_Users` and signed back in as Emma. Windows denied access to `\\DC01\HR`. I then [opened Finance as Emma](P2-05-Emma-Finance-Access-Retained.png) to make sure I hadn’t taken away access she still needed.

## AR-02 · Olivia lost access she needed

I [confirmed that Olivia could open HR](P2-06-Olivia-HR-Access-Baseline.png) before I removed her from `GG_HR_Users`. Once she lost that membership, she could no longer open the same share.

I restored her HR membership, signed in again and [opened the HR share as Olivia](P2-08-Olivia-HR-Access-Restored.png). I left the shared folder permissions alone. Changing them would have affected other users when the discrepancy was specific to Olivia’s account.

## AR-03 · Liam’s account was active without a department group

Liam’s row in the baseline had a blank department and no listed department group. I re-enabled his account to simulate an offboarding error. A review limited to department groups would have missed it.

| After I introduced the error | After I disabled the account |
|---|---|
| ![PowerShell shows liam.carter enabled](P2-09-Liam-Leaver-Account-Active.png) | ![PowerShell shows liam.carter disabled](P2-10-Liam-Leaver-Account-Disabled.png) |

I checked `Enabled` with `Get-ADUser`, then [confirmed the username on CLIENT01](P2-11a-Liam-SIgnIn-Identity.png) and [verified that Windows blocked a new sign-in](P2-11b-Liam-SignIn-Blocked.png) while DC01 was online. I didn’t test existing sessions or cached offline sign-ins.

## What I’d check in the next review

I’d keep account status in the review even for people with no department groups. For transfers, I’d record two results side by side: whether the old share is blocked and whether the new one still opens. That would make it easier to spot a fix that accidentally removed both.

These client checks covered three test accounts. Opening a share showed whether the user could browse it. It didn’t tell me which files anyone had read. In my [Wazuh monitoring lab](https://github.com/TEKKKKK/ad-security-monitoring-wazuh-lab), I followed Emma’s group changes in the domain controller’s security log to see who made them and how long the membership lasted.
