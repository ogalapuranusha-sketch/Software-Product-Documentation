# Add users to TaskFlow

## Overview
This guide describes how to add new users to TaskFlow and assign roles to them.

## Before you begin
Ensure that:

- TaskFlow is installed and running on your server.  
    For detailed instructions, see the [Installation guide](../installation-and-configuration/installation.md).

- You are logged in to TaskFlow.
- You have administrator permissions.  
    For details on administrator permissions, see the [User roles and permissions](../reference/roles-and-permissions.md).

## Add users
1. In the main navigation sidebar, select **Settings**.
2. Select **User Management**.  
    The User Management page displays the list of existing users, including their names, roles and statuses.
3. On the User Management page, click **Add User**.  
    The Add User form appears.
4. Complete the following required fields:
    - In the **Full name** field, enter the new user's full name (2-100 characters). Use only letters, spaces, hyphens and apostrophes.
    - In the **Email address** field, enter a valid, unique email address of up to 254 characters.
    - In the **Role** field, select a role from the drop-down list.  
    Available roles are:
        - Administrator
        - Project Manager
        - Team Member
5. Click **Add User** to create the user account.

## Expected result

After successful user account creation:

- The message **User added successfully.** appears.
- The Add User form closes.
- The new user appears in the user list with **Pending** status.

If SMTP is configured, TaskFlow automatically sends an
invitation email to the new user's registered email address.

## Share an activation link manually
If SMTP is not configured:  

1. On the User Management page, locate the newly added user with **Pending** status.

2. Select **Copy Activation Link** for the user.

3. Securely share the copied activation link with the intended user.

    !!! note
        Activation links expire after 24 hours and can be used only once.

## Next steps
The invited user must activate their account before logging in to TaskFlow. For instructions, see [Activate your TaskFlow account](activate-user-account.md).