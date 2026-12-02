Project 03 – Windows User and Account Management

1. Project Overview

This project focuses on local Windows user account administration, security groups, and user permissions.

The objective was to create a test account, verify its privileges, inspect group memberships, and practice basic account management tasks.

2. Environment

* Device: HP ProBook 450 G7
* Operating System: Windows 11 Professional
* RAM: 8 GB
* Processor: Intel Core i5-10210U
* Account used for administration: pc travail
* Test account: Helpdesk-Test

3. Tools Used

* Windows Settings
* User Accounts (netplwiz)
* Command Prompt
* Local Users and Groups (lusrmgr.msc)
* Device Manager
* Windows account management tools

4. Practical Tasks

A. Local User Account Creation

Created a local Windows account named Helpdesk-Test.

The account was configured as a Standard User rather than an Administrator.

B. User Permission Verification

Executed:

net session

Result:

Access denied.

This demonstrated that the standard user account did not have the elevated privileges required for this operation.

C. Security Group Inspection

Executed:

whoami /groups

Identified the following membership:

* BUILTIN\Users
* No Administrators group membership
* Medium integrity level

D. User Account Information

Executed:

net user Helpdesk-Test

Results:

* Account active: Yes
* Local group membership: Users
* Global group membership: None

E. Local Group Management

Used lusrmgr.msc to inspect the test account’s properties and group membership.

Verified that the account belonged to the Users group.

Also checked that Windows recognized the Administrators group, without adding the test account to it.

F. Device Manager Permission Test

Opened Device Manager using the standard user account.

Inspected the network adapter management options and observed the device uninstall confirmation dialog.

Cancelled the operation without uninstalling the Wi-Fi driver.

G. Password Reset Procedure

Inspected the Windows password reset warning through Local Users and Groups.

Cancelled the operation to avoid unnecessary changes to the test account.

H. Account Disable and Re-enable

Disabled the Helpdesk-Test account and then re-enabled it.

Verified that the account was returned to its active state.

5. Final Outcome

* Successfully created a local standard user account.
* Verified standard user permissions.
* Inspected Windows security group memberships.
* Identified account properties using Command Prompt.
* Practiced local user and group administration.
* Inspected device management permissions.
* Reviewed the password reset procedure.
* Successfully disabled and re-enabled a local account.

6. Skills Practiced

* Windows user account management
* Local security groups
* User permissions and access control
* Command-line administration
* Basic Windows troubleshooting
* Local account administration

7. Project Type

Personal hands-on IT support lab.

This project was completed in a personal Windows 11 environment for practical learning and IT Support / Helpdesk portfolio development.
