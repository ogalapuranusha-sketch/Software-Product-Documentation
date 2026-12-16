# Deactivate a user account

## Overview
This guide describes how administrators can deactivate a user account in TaskFlow.

## Before you begin
Ensure that:  

- You have administrator permissions.
- The user account has an **Active** or **Pending** status.
- All incomplete tasks assigned to the user have been reassigned.
- If the user is a project manager, all active projects owned by the user have been reassigned to another eligible project manager.

### Deactivation restrictions
- You cannot deactivate your own account.
- You cannot deactivate the last active administrator account.

## Deactivate a user account
1. In the main navigation sidebar, select **Settings**.
2. Select **User Management**.
3. Locate the user account to be deactivated.
4. In the corresponding user row, click **More Options** (three-dot icon).
5. Select **Deactivate User**.      
    The **Deactivate User** confirmation dialog appears.
6. In the **Deactivate User** confirmation dialog, click **Deactivate**.

## Expected result
After successful deactivation:  

- The success message **User deactivated successfully.** appears.
- The confirmation dialog closes.
- The user list refreshes automatically.
- The user's account status changes to **Inactive** in the user list.
- The user's existing login sessions are terminated.
- The user can no longer log in to TaskFlow.
- The user is no longer available for new task assignments.
- Any unused account activation links are invalidated.
- Existing task history is retained.

!!! note
    The user account is not permanently deleted.

## Impact of user deactivation
The following table describes the impact of account deactivation on existing tasks.

|Task status|Impact|
|----|----|
|**To Do**|	Must be reassigned before deactivation.|
|**In Progress**|	Must be reassigned before deactivation.|
|**Done**|	Remains associated with the deactivated user.|

!!! note
    The application does not automatically delete, reassign or change the status of existing tasks during account deactivation.

## Troubleshooting

|Error message|	Cause | Resolution|
|---|----|----|
|Access denied| Insufficient permissions|Log in to TaskFlow using an administrator account.|
|You cannot deactivate your own account| Administrator attempts self-deactivation| Ask another active administrator to deactivate your account.|
|The last active administrator cannot be deactivated| Deactivation would leave TaskFlow without an active administrator.|Ensure another administrator account is active before attempting deactivation.|
|Reassign all incomplete tasks before deactivating this user| User has incomplete assigned tasks| Reassign all incomplete tasks and retry deactivation.|
|Reassign active projects before deactivating this user| User owns active projects| Reassign the active projects to another eligible project manager and retry deactivation.|
|User account is already inactive| Account is already inactive| No action is required. The user account is already inactive.|