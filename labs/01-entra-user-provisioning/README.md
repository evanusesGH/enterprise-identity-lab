Markdown
# Create a New User provisioning Lab
> **Identity administration lab:** Provision a cloud-only member account, configure its directory attributes, review access assignments, and apply identity lifecycle and least-privilege principles.

| Lab detail | Value |
| --- | --- |
| Author | Evan Davis |
| Environment | Faith Driven Tech Labs Microsoft Entra ID tenant |
| Platform | Microsoft Entra ID and the Azure portal |
| Lab type | Identity provisioning and lifecycle administration |
| Account created | Cloud-only member user |

## Overview

This lab demonstrates how to create a cloud-only member account in Microsoft Entra ID through the Azure portal. It covers account provisioning, identity attribute configuration, assignment review, validation, and secure cleanup.

The lab intentionally separates identity creation from access assignment. Creating an account does not automatically justify group membership, application access, or an administrative role.

## Objectives

By completing this lab, I demonstrated the ability to:

- Provision a cloud identity in Microsoft Entra ID.
- Configure a user principal name (UPN) and directory attributes.
- Distinguish an internal member account from an external guest identity.
- Review groups, administrative units, and directory roles before provisioning.
- Apply least privilege during the joiner phase of the identity lifecycle.
- Validate the resulting directory object and identify relevant audit evidence.
- Securely retire a temporary lab identity.

## Prerequisites

- Access to an active Microsoft Entra tenant.
- An account permitted to create users. The **User Administrator** role is sufficient; **Global Administrator** is not required.
- A defined naming convention for user principal names and display names.
- An approved creation request and, in a production environment, a documented owner or manager.

> [!NOTE]
> The screenshots use `lab.user` and **Lab User** as demonstration values. Replace them with approved organizational values when performing this procedure in another environment.

> [!IMPORTANT]
> Do not assign directory roles, administrative units, applications, or groups without a documented requirement and appropriate approval.

## Procedure

### 1. Open the Users workspace

Sign in to the Azure portal with an authorized administrative account. Navigate to **Microsoft Entra ID > Users > All users**.

You can also open the [All users workspace](https://portal.azure.com/#view/Microsoft_AAD_UsersAndTenants/UserManagementMenuBlade/~/AllUsers) directly.

![Microsoft Entra ID All users workspace in the Azure portal](assets/01-all-users-workspace.png)

### 2. Start the internal-user creation workflow

Select **New user**, and then choose **Create new user**. This option provisions an internal member account in the tenant. Use **Invite external user** when onboarding a business-to-business guest identity.

![Selecting New user from the All users workspace](assets/02-select-new-user.png)

![Choosing Create new user for an internal tenant identity](assets/03-create-new-user-option.png)

### 3. Configure the account basics

On the **Basics** tab, enter the identity values shown below. Confirm the selected tenant domain before continuing.

| Field | Lab value | Administrative guidance |
| --- | --- | --- |
| User principal name | `lab.user` | Follow the approved sign-in naming convention and verify the domain suffix. |
| Display name | `Lab User` | Use a recognizable, human-readable name. |
| Password | Auto-generated | Transmit the temporary credential through an approved secure method. Require a change at first sign-in when the workflow permits. |
| Account enabled | Yes | Enable the account only when it is authorized and ready for use. |

![User principal name field on the Basics tab](assets/04-enter-user-principal-name.png)

![Display name field after entering the lab username](assets/05-enter-display-name.png)

![Completed Basics tab before continuing to Properties](assets/06-review-account-basics.png)

### 4. Populate identity properties

Select **Next: Properties** and enter the attributes required for the identity record. For this lab, I used:

- **First name:** `Lab`
- **Last name:** `User`
- **Job title:** `Lab User 1`

In a production tenant, these values should come from an authoritative HR system or a management-approved request rather than placeholder data.

![Properties tab with identity and job-information fields](assets/07-open-properties.png)

![First name populated with the lab value](assets/08-enter-first-name.png)

![Last name populated and Job title selected for entry](assets/09-enter-last-name-and-job-title.png)

> [!TIP]
> Accurate attributes support dynamic group rules, access reviews, reporting, and downstream provisioning. Poor identity data can produce incorrect access decisions.

### 5. Review assignments

Select **Next: Assignments** and review the available administrative-unit, group, and directory-role assignments. I intentionally left all assignments blank because this lab did not include an approved access requirement.

![Continuing from Properties to Assignments](assets/10-continue-to-assignments.png)

![Assignments tab with no administrative units, groups, or roles selected](assets/11-review-empty-assignments.png)

> [!IMPORTANT]
> A new identity should not receive access merely because the portal offers assignment options during creation. Assign access only through an approved request or defined birthright-access policy.

### 6. Review and create the identity

Select **Next: Review + create**. Verify the UPN, display name, account status, properties, and assignments. After confirming that the values match the request, select **Create**.

![Review and create page showing the proposed identity configuration](assets/12-review-and-create.png)

> [!WARNING]
> Do not place temporary passwords in tickets, screenshots, repositories, or unencrypted messages. Use an approved secure-delivery method and require the credential to be changed at first use.

## Validation

After the portal reports successful creation:

1. Return to **All users** and search for **Lab User** or the full UPN.
2. Open the user object and verify its display name, UPN, user type, account-enabled state, and populated properties.
3. Confirm that no unintended groups, administrative units, or directory roles were assigned.
4. Review the audit log and confirm that the **Add user** event completed under the expected administrator identity.
5. If sign-in testing is in scope, sign in as the lab user and confirm the expected first-sign-in password behavior.

### Expected result

A cloud-only member identity named **Lab User** exists in Microsoft Entra ID with the intended UPN and attributes, no unapproved access assignments, and a traceable creation event.

## Cleanup

When testing is complete:

1. Disable the account if additional review or evidence collection is required.
2. Remove test group memberships, application assignments, or roles added during later exercises.
3. Delete the user when it is no longer needed and confirm that it appears under **Deleted users**.
4. Permanently delete the object only when recovery is no longer required and applicable retention requirements permit it.

## Security observations

- **Identity lifecycle:** Provisioning is only the first phase. Ownership, review, modification, disabling, and deletion must also be defined.
- **Least privilege:** Separating account creation from privileged-access assignment reduces accidental overprovisioning.
- **Attribute integrity:** Reliable identity data improves access-policy decisions and reduces downstream provisioning errors.
- **Auditability:** Creation and assignment events should be traceable to an authorized administrator and an approved business request.
- **Credential security:** Temporary credentials require controlled delivery and prompt replacement.

## Skills demonstrated

- Microsoft Entra ID user administration
- Cloud identity provisioning and identity lifecycle management
- User principal name and directory-attribute configuration
- Role-based access control and least-privilege analysis
- Administrative validation and audit-log review
- Secure account cleanup
- Evidence-based technical documentation

## Additional walkthrough

An interactive version of the original procedure is available in [Scribe](https://scribehow.com/o/JOeP4UgQRDSz603P-UdrRQ/viewer/How_To_Create_A_New_User_In_Azure_Active_Directory__KvYeqKtVTmeHpgZP9t3T2A).

## Terminology

Microsoft renamed Azure Active Directory to **Microsoft Entra ID** in 2023. Some portal URLs and legacy interface elements may still use **AAD** or **Azure AD** identifiers; this guide uses the current product name.

## Evidence statement

All screenshots were captured by Evan Davis in the Faith Driven Tech Labs Microsoft Entra lab tenant. The values shown are lab identities created for demonstration and documentation purposes.
