# Task management user guide

## Overview
This guide describes how to create tasks, assign tasks to project members and update task status in TaskFlow.

## Create a task

### Prerequisites

Ensure that:

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow with the **Administrator** or **Project Manager** role.
- The project in which you want to create a task has **Active** status.
- If you are a project manager, you own the project in which you want to create a task.

### To create a task

1. In the main navigation sidebar, select **Projects**.  
    The **Projects** page appears, displaying projects accessible to you. 
2. In the **Project Name** column, click the name of the project in which you want to create a task.  
    The **Project Details** page appears.
3. Select the **Tasks** tab.
4. Click **Create Task**.   
    The **Create Task** form appears.
5. In the **Create Task** form, complete the following fields:
    - In the **Task Title** field, enter a task title of 3–150 characters.
    - Optionally, enter a task description of up to 2,000 characters in the **Description** field.
    - Optionally, select an active project member from the **Assignee** drop-down list.
    - From the **Priority** drop-down list, select one of the following values:
        - **Low**
        - **Medium**
        - **High**
        - **Critical**
    - In the **Due Date** field, use the date picker to select a date within the project's start and end dates.
    - Optionally, click **Choose file** in the **Attachments** field and select a file to attach.

        The supported file formats are as follows:  

        - PDF
        - PNG
        - JPG
        - DOCX  

        The default maximum attachment size is 10 MB per file.

    !!! note
        The maximum attachment size is configurable through the `MAX_UPLOAD_SIZE` environment variable.

6. Click **Create Task**.

    !!! note
        To cancel task creation, click **Cancel**.

### Expected result

- The message **Task created successfully.** appears. 
- The **Create Task** form closes, and the **Tasks** tab of the **Project Details** page refreshes to display the newly created task with **To Do** status.
- If an assignee is selected, the task also appears on the assigned user's **My Tasks** page.

### Troubleshooting
If validation fails, the **Create Task** form remains open, previously entered field values are retained and the task is not created. Correct the errors and retry task creation.

The following errors can occur when creating a task in TaskFlow: 

|Error message|	Cause|	Resolution|
|---|----|----|
|**This field is required.**|	A mandatory field is left empty.|	Complete all mandatory fields.|
|**Task title must contain 3–150 characters.**|	The task title does not meet the length requirements.|	Enter a task title containing 3–150 characters.|
|**Description cannot exceed 2,000 characters.**|	The description exceeds the maximum length.|	Reduce the description to 2,000 characters or fewer.|
|**Select an active project member.**|	The selected assignee is inactive or is no longer a project member.|	Select an active project member or leave the **Assignee** field empty.|
|**Invalid task due date**|	The selected due date falls outside the project duration.|	Select a date within the project start and end dates.|
|**File size exceeds allowed limit**|An attachment exceeds the configured maximum file size.|	Reduce the file size or select a smaller file.|
|**Unsupported file format**|	The selected attachment has an unsupported file format.|	Select a PDF, PNG, JPG or DOCX file.|
|**Access denied**|	The user has insufficient permissions to create tasks.|	Contact the administrator or the project manager who owns the project.|
|**Unable to create task. Please try again.**|	The task creation operation failed.| Retry task creation.|

## Assign a task

### Prerequisites

Ensure that:

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow with the **Administrator** or **Project Manager** role.
- The project has **Active** status.
- At least one active project member is available for task assignment.
- The task has **To Do** or **In Progress** status.
- If you are a project manager, you own the project containing the task you want to assign.

### To assign a task

1. In the main navigation sidebar, select **Projects**.  
    The **Projects** page appears, displaying projects accessible to you. 
2. In the **Project Name** column, click the name of the project containing the task you want to assign.  
    The **Project Details** page appears.
3. Select the **Tasks** tab.  
    The tasks associated with the selected project are displayed.
4. Click the title of the task you want to assign.  
    The **Task Details** page appears with the selected task's title as the page heading.
5. Click **Assign Task** on the **Task Details** page.  
    The **Assign Task** dialog appears.
6. In the **Assign Task** dialog, select an active project member from the **Assignee** drop-down list.
7. Click **Assign**.

    !!! note
        To cancel task assignment, click **Cancel**.

### Expected result

- The message **Task assigned successfully.** appears.
- The **Assign Task** dialog closes.
- The **Task Details** page refreshes to display the selected user's name in the **Assignee** field.
- The task appears on the assigned user's **My Tasks** page.
- The task retains its existing status, priority, due date and other task details.
- The assignment is recorded in the task's **Activity History** tab.

### Troubleshooting

If task assignment fails, the **Assign Task** dialog remains open, the assignee selection, if any, is retained and the task's existing assignee information remains unchanged. Resolve the error and retry the assignment.

!!! note
    Assignment errors may occur if the project status, task status or user permissions change after the **Assign Task** dialog is opened.

|Error message	|Cause|	Resolution|
|------|------|-----|
|**This field is required.**|	No assignee is selected.|	Select an active project member from the **Assignee** drop-down list.|
|**Select an active project member.**|	The selected assignee is no longer active or is no longer a member of the project.|	Select another active project member.|
|**Tasks in archived projects cannot be assigned.**|	The project has been archived.|	Ask an administrator to restore the project before assigning the task.|
|**Completed tasks cannot be assigned.**|	The task has **Done** status.|Reopen the task by changing its status to **In Progress** before assigning it. For instructions, see [Update task status](#update-task-status).|
|**Access denied**|	The logged-in user has insufficient permissions to assign the task.|	Contact an administrator or the project manager who owns the project.|
|**Unable to assign task. Please try again.**|	The task assignment operation failed.|	Retry the assignment.|

## Update task status

### Prerequisites

Ensure that:

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow with the **Administrator**, **Project Manager** or **Team Member** role.
- The project has **Active** status.
- If you are a team member, the task is assigned to you and has **To Do** or **In Progress** status.
- If you are a project manager, you own the project containing the task whose status you want to update.

!!! note
    Only administrators and authorized project managers can reopen completed tasks by changing their status from **Done** to **In Progress**.

### Supported status transitions

| Current status | Allowed new status |
|---|---|
| To Do | In Progress |
| In Progress | Done |
| Done | In Progress (administrators and authorized project managers only) |

Direct transition from **To Do** to **Done** is not permitted.

### To update task status
1. In the main navigation sidebar, select **Projects**.  
    The **Projects** page appears, displaying projects accessible to you. 
2. In the **Project Name** column, click the name of the project containing the task whose status you want to update.  
    The **Project Details** page appears.
3. Select the **Tasks** tab.  
    The tasks associated with the selected project are displayed.
4. Click the title of the task whose status you want to update.  
    The **Task Details** page appears with the selected task's title as the page heading.
5. Click **Update Status** on the **Task Details** page.  
    The **Update Task Status** dialog appears.
6. Select a permitted status from the **New Status** drop-down list.
7. Click **Update**.

    !!! note
        To cancel the task status update, click **Cancel**.

### Expected result

- The message **Task status updated successfully.** appears.
- The **Update Task Status** dialog closes.
- The **Task Details** page refreshes to display the updated task status.
- The updated status is reflected in the **Tasks** tab of the **Project Details** page.
- If the task is assigned, the updated status is reflected on the assignee's **My Tasks** page.
- The task retains its existing assignee, priority, due date and other task details.
- The status change is recorded in the task's **Activity History** tab.

### Troubleshooting

If the task status update fails, the **Update Task Status** dialog remains open, the new status selection, if any, is retained and the task's existing status remains unchanged. Resolve the error and retry the update.

!!! note
    Errors may occur if the project status, task status, task assignment or user permissions change after the **Update Task Status** dialog is opened.

| Error message | Cause | Resolution |
|---|---|---|
| **This field is required.** | No new status is selected. | Select a permitted status from the **New Status** drop-down list. |
| **Invalid status transition** | The selected status transition is not permitted for the task's current status. | Close the **Update Task Status** dialog, refresh the **Task Details** page and retry the update using a permitted status transition.|
| **Tasks in archived projects cannot be updated.** | The project has been archived. | Ask an administrator to restore the project before updating the task status. |
| **Access denied** | The logged-in user has insufficient permissions to update the task status. | Contact an administrator or the project manager who owns the project. |
| **Unable to update task status. Please try again.** | The task status update operation failed. | Retry the status update. |

## Related documentation

- [Project management](project-management.md)
- [Roles and permissions](../reference/roles-and-permissions.md)
- [Task lifecycle](../reference/task-lifecycle.md)

