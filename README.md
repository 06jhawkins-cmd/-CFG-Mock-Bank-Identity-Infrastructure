# CFG Mock Bank - Enterprise Network Identity Infrastructure

I built an on-premises identity infrastructure for a fictional bank using Windows Server 2022, Active Directory and PowerShell. My goal was to understand how IAM teams manage employee identities, enforce Least Privilege and automate access throughout the identity lifecycle.

---

## Key Accomplishments

- Provisioned 50 initial teller accounts and 3,000 additional mock employee accounts using PowerShell.
- Configured Group Policy, RBAC, NTFS permissions and delegated help desk access.
- Identified and removed 100 excessive group memberships through an automated access review.
- Automated employee onboarding, offboarding and lifecycle reporting.
- Simulated Just-In-Time privileged access with a 30-second access window and CSV audit logging.

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Windows Server 2022 / VirtualBox | On-premises lab infrastructure |
| Active Directory Domain Services (AD DS) / ADUC | Identity and group management |
| PowerShell / PowerShell ISE | Provisioning, access reviews and automation |
| Group Policy (GPO) | Account and workstation security settings |
| Security Groups / NTFS ACLs | RBAC and resource permissions |
| Delegation of Control Wizard | Scoped help desk permissions |
| DCDIAG | Domain controller health checks |
| CSV / Notepad | Employee source data and audit reporting |

---

## Table of Contents

1. [Active Directory Setup](#active-directory-setup)
2. [Group Policy and Security](#group-policy-and-security)
3. [Bulk User Provisioning](#bulk-user-provisioning)
4. [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
5. [Identity Governance and Access Reviews](#identity-governance-and-access-reviews)
6. [Help Desk Access Delegation](#help-desk-access-delegation)
7. [Employee Onboarding](#employee-onboarding)
8. [Employee Offboarding](#employee-offboarding)
9. [Lifecycle Auditing and Reporting](#lifecycle-auditing-and-reporting)
10. [Privileged Access Management (PAM)](#privileged-access-management-pam)
11. [Just-In-Time (JIT) Access](#just-in-time-jit-access)
12. [JIT Access Auditing](#jit-access-auditing)

---

## Active Directory Setup

**Friday, October 2, 2026**

### 1. Setting up the domain controller

I created a VirtualBox VM named CFG-Bank-DC01 with 4 GB RAM, 2 CPUs and a 50 GB drive. I installed Windows Server 2022, added the AD DS role and promoted the server to a domain controller for cfgmockbank.local. I then signed in using my domain administrator account.

---

**Saturday, October 3, 2026**

### 2. Creating Organizational Units (OUs)

I created Bank_Staff and a nested Tellers OU instead of using the default Users container. This separates employee accounts from default directory objects and lets me apply Group Policies at the appropriate OU level.

### 3. Automating the first 50 user accounts

I used PowerShell and AI assistance to generate C:\TellersList.csv and build a bulk provisioning script. VirtualBox clipboard issues caused missing characters, so I worked around them using parameter splatting (a hash table of parameters passed to a command).

![My Automated PowerShell Logging Output Success](saturday_3_powershell_success.png)

The script created 50 teller accounts in under three seconds with unique login attributes and a required password change at first logon. I verified the accounts in Active Directory Users and Computers (ADUC).

![My Active Directory Users Verification Grid](saturday_4_ad_users_verified.png)

---

## Group Policy and Security

**Sunday, October 4, 2026**

### 1. Configuring Group Policy Objects (GPOs)

Now that I had 50 bank tellers, I needed to enforce security rules. OUs organize users, security groups control access, and GPOs apply configuration and security settings.

I configured an account lockout threshold of three failed attempts with a 30-minute lockout duration to limit password guessing. I also configured a 600-second inactivity limit to protect unattended workstations.

### 2. Applying the policies

I ran gpupdate /force to refresh Group Policy and documented both configurations.

![My Group Policy Account Lockout Rules](sunday_5_lockout_configured.png)

![My Group Policy 10-Minute Idle Timeout Rule](sunday_6_timeout_configured.png)

---

## Bulk User Provisioning

**Friday, October 9, 2026**

### 1. Expanding the OU structure

I created Managers, Accounting and HR OUs under Bank_Staff so my script could place employees into their correct departments.

![My Custom Corporate Banking OU Directory Tree](friday_6_ou_structure_active.png)

### 2. Auditing domain controller health

Before importing thousands of users, I ran dcdiag /v and reviewed the results for successful domain controller diagnostic tests.

![My Successful Domain Controller Health Diagnostics](friday_7_dcdiag_audit_passed.png)

---

**Saturday, October 10, 2026**

### 3. Provisioning 3,000 mock employees

I generated C:\EnterpriseStaff.csv with 3,000 employee records distributed across four departments. With AI assistance, I reviewed, modified and executed a PowerShell script that read each CSV row, mapped the department to its target OU and created the account with a required password change at first logon. The import completed in under three minutes.

![My Automated 3000-User Ingestion Logging Success](saturday_3_powershell_success.png)

### 4. Verifying account placement

I opened ADUC and checked that the accounts were placed in their intended department OUs.

![Automated User Accounts Populating Accounting OU](saturday_4_accounting_verification.png)

![Automated User Accounts Populating HR OU](saturday_5_hr_verification.png)

![Automated User Accounts Populating Managers OU](saturday_6_managers_verification.png)

---

## Role-Based Access Control (RBAC)

**Sunday, October 11, 2026**

### 1. Creating security groups

I created SG-Teller-Team and SG-Accounting-Team as Global Security Groups and added test users to each. Unlike OUs, security groups can be used to assign permissions to resources based on a user's role.

![Accounting Global Security Group Object Active](sunday_4_accounting_group_active.png)

![Teller Global Security Group Object Active](sunday_5_teller_group_active.png)

### 2. Configuring NTFS permissions

I created C:\CFG-Bank-Vault with a mock financial file named Master_Ledger.txt. I configured its Access Control Lists (ACLs) to grant the accounting group Read/Write access and explicitly deny the teller group access. This demonstrates the Principle of Least Privilege.

![Enforcing Allowed Rights for the Accounting Role](sunday_6_vault_accounting_allowed.png)

![Enforcing Full Deny Blocks for the Teller Role](sunday_7_vault_teller_denied.png)

### 3. Troubleshooting domain controller sign-in

When I tried signing into the domain controller as a standard teller, Windows returned “The sign-in method you're trying to use isn't allowed.” I learned that standard users are normally restricted from interactive sign-in to domain controllers. In a real environment, employees would access resources from client workstations. This blocked sign-in was not itself a test of the folder ACLs.

---

## Identity Governance and Access Reviews

**Friday, October 16, 2026**

### 1. Simulating access creep

I used an AI-assisted PowerShell script to add 100 teller accounts to SG-Branch-Managers, simulating employees who accumulated access they no longer needed.

The script initially failed because the target group did not exist. I created the group, but the script still returned no users. Using Get-ADUser, I discovered that the Department attribute was blank even though the accounts were in the correct OUs. I changed the filter to select users directly from the Tellers OU and successfully staged the test.

![My Automated Access Creep Staging Script Execution](friday_9_access_creep_staged.png)

---

**Saturday, October 17, 2026**

### 2. Running an automated access review

Because the Department attribute was blank, I used each group member's Distinguished Name (DN) to identify accounts located in OU=Tellers. This flagged the 100 tellers who should not have manager access.

![My Automated Access Creep Vulnerability Detection Output](saturday_7_access_creep_detected.png)

### 3. Remediating excessive access

I used Remove-ADGroupMember with -Confirm:$false to remove the flagged users without individual confirmation prompts. The cleanup completed in under two seconds.

![My Automated Remediation Loop Processing Initial Accounts](saturday_8_remediation_start.png)

![My Automated Remediation Loop Successfully Processing Remaining Accounts](saturday_9_remediation_complete.png)

### 4. Verifying remediation

I queried SG-Branch-Managers again and confirmed that zero tellers remained in the group. This is how I verified that the excessive group memberships had been removed.

![My Live Post-Remediation Verification Success Proof](saturday_10_governance_verified.png)

---

## Help Desk Access Delegation

**Sunday, October 18, 2026**

### 1. Creating a delegated help desk role

Help desk staff need to reset passwords without having Domain Admin privileges. I created SG-Helpdesk-Staff and added my test account, employee50.

![My Automated Custom Help Desk Group Configuration](sunday_7_helpdesk_group_properties.png)

### 2. Delegating password reset permissions

I used the Delegation of Control Wizard on the Tellers OU to grant the help desk group password reset permissions within that OU. This delegation does not grant the same permissions over the Managers OU or the entire domain.

![My Custom Administrative Task Delegation Configuration](sunday_8_delegation_wizard_tasks.png)

---

## Employee Onboarding

**Friday, October 23, 2026**

### 1. Preparing employee data

I created C:\NewBankStaff.csv with employee names, login IDs, job titles and departments to simulate HR onboarding data.

![Creating the Source Employee Onboarding Data Sheet](friday_1_csv_creation.png)

### 2. Writing more of the PowerShell script myself

Instead of having AI write the entire script, I used a starter framework and filled in the missing variables and parameters myself, including $TargetOU and the New-ADUser parameters. This helped me understand the provisioning logic rather than just running generated code.

![Executing the Completed Ingestion Automation Loop](friday_2_onboarding_script.png)

### 3. Automating account creation

I ran the script to import the CSV, map each department to its OU and provision the employee accounts.

![Successful Terminal Verification Logs for User Provisioning](friday_3_provisioning_success.png)

### 4. Assigning role-based access

I verified that mvance was added to SG-Teller-Team and ereyes was added to SG-Accounting-Team. Creating an account is only part of onboarding; employees also need the appropriate entitlements for their role.

![Verifying Automated Group Membership Allocation](friday_4_group_membership.png)

![Verifying Automated Group Membership Allocation](friday_4_group_membershipcontinued.png)

### 5. Configuring folder permissions

I configured NTFS permissions on C:\Tellers Info and C:\CFG Accounting info, assigning Full Control to the respective role groups. During verification, mvance did not appear in the expected ADUC view despite the script reporting success. The original notes do not document the resolution of that display issue.

![Enforcing Custom NTFS Security Rights over Group Folders](friday_5_folder_acls.png)

![Enforcing Custom NTFS Security Rights over Group Folders](friday_5_folder_aclscontiuned.png)

---

## Employee Offboarding

**Saturday, October 24, 2026**

### 1. Disabling the account and removing access

I built a PowerShell offboarding script for mvance. I simplified the AI-generated group lookup to target SG-Teller-Team directly, then used Disable-ADAccount, reset the password to a randomly generated value and removed the user from the group using Remove-ADGroupMember.

### 2. Moving the disabled account

I created OU=Disabled,OU=Bank_Staff,DC=cfgmockbank,DC=local and filled in the script variables to move the disabled user out of the active staff OU. I verified the disabled account and group removal in ADUC.

![Verifying Disabled User and Group Stripping Inside ADUC Console](saturday_2_aduc_verification.png)

This workflow removes the documented on-premises access. It does not by itself prove that existing sessions or every other entitlement have been revoked.

---

## Lifecycle Auditing and Reporting

**Sunday, October 25, 2026**

### 1. Collecting account information

For onboarding, I imported data into Active Directory. For auditing, I reversed that process and exported data from Active Directory. I queried ereyes and mvance for their whenCreated timestamps, account status and directory paths.

### 2. Exporting the audit report

I used [PSCustomObject] to structure the results and Export-Csv with -NoTypeInformation to create C:\Onboard_Offboard_Audit.csv. I verified the exported data in Notepad.

![Successful Execution of the Compliance Reporting Audit Script](sunday_1_compliance_success.png)

![Verifying Raw Compiled CSV Audit Logs Inside Notepad](sunday_2_notepad_verification.png)

---

## Privileged Access Management (PAM)

**Friday, October 30, 2026**

### 1. Separating administrative accounts

I created admin-jhawk and added it to Domain Admins. The goal was to keep administrative tasks separate from daily activities such as email and web browsing.

### 2. Troubleshooting and testing error handling

I noticed that the AI-generated script was missing the $TargetGroup variable, so I declared it myself. To test try/catch error handling, I intentionally used an unsupported console color, Orange, and observed the exception being caught.

![Trapping Syntax Exceptions Dynamically Inside the Catch Wrapper](friday_1_trap_exception.png)

### 3. Verifying the privileged group change

I corrected the color to white, ran the script as an administrator and verified the successful group modification. I then checked employee50's membership in Domain Admins directly.

![Successful Execution of the Repaired Privilege Verification Script](friday_2_verification_success.png)

![Verifying Employee 50 Membership Directly Inside Domain Admins Properties](friday_3_manual_verification.png)

---

## Just-In-Time (JIT) Access

**Saturday, October 31, 2026**

### 1. Simulating temporary privileged access

Permanent administrative access increases risk. I built a PowerShell script to simulate Just-In-Time access by temporarily adding employee50 to Domain Admins, using Start-Sleep for a 30-second access window and removing the membership afterward. I included try/catch error handling and cleanup logic for unexpected errors.

### 2. Verifying temporary membership and cleanup

I monitored the Domain Admins group while the script ran and verified that employee50 was a member during the access window.

![Monitoring Temporary High-Privilege Allocation During the Open JIT Window](saturday_1_jit_active.png)

After 30 seconds, the script removed the account from the group.

![Successful Execution of the Automated Cleanup and Access Revocation](saturday_2_jit_expired.png)

This is a lab simulation of JIT access, not a production PAM solution. The timer depends on the script continuing to run, and removing group membership does not necessarily invalidate existing access tokens.

---

## JIT Access Auditing

**Sunday, November 1, 2026**

### 1. Recording privileged access activity

I expanded my JIT script using Get-Date to record when employee50 was added to and removed from Domain Admins. I used [PSCustomObject] to record the employee ID, group name, start time, end time and cleanup status (CLEANLY_REVOKED).

### 2. Exporting and verifying the audit log

I used Export-Csv with -NoTypeInformation to create C:\JIT_Compliance_Audit.csv and checked the exported records in Notepad. This provides an audit trail of the temporary group membership changes in my lab.

![Successful Execution of the Audited JIT Lifecycle Script](sunday__compliance_success.png)

![Verifying Raw Compiled CSV Audit Logs Inside Notepad](sunday__notepad_verification.png)
