# Project management user guide

## Overview
This guide describes how to create, view, edit, archive and restore projects in TaskFlow.

## Create a project

### Prerequisites
Ensure that:

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow with the **Administrator** or **Project Manager** role.
- At least one active user with the Project Manager role is available for project assignment.

### To create a project
1. In the main navigation sidebar, select **Projects**.  
    The **Projects** page appears.

2. Click **Create Project** in the upper-right corner of the **Projects** page.  
    The **Create Project** form appears.

3. In the **Create Project** form, complete the following fields:  

    - In the **Project Name** field, enter a project name of 3–100 characters. The name must be unique among active projects.
    - Optionally, enter a project description of up to 500 characters in the **Description** field.
    - In the **Start Date** field, select a valid start date using the date picker.
    - In the **End Date** field, select a date that is on or after the start date.
    - From the **Project Manager** drop-down list, select an active user with a Project Manager role.

4. Click **Create Project**.

    !!! note
        To cancel project creation, click **Cancel**.

### Expected result
The newly created project appears on the **Projects** page with **Active** status.  

The assigned project manager can add team members through the project's **Members** tab.

### Troubleshooting
|Error message|	Cause|	Resolution|
|----|----|----|
|**Project name already exists**|An active project has the same name.|	Enter a unique project name and retry.|
|**Access denied**|	Insufficient permissions.|Log in using an Administrator or Project Manager account.|

## View a project

### Prerequisites

Ensure that:

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow.

### To view a project
1. In the main navigation sidebar, select **Projects**.  
    The **Projects** page appears, displaying projects accessible to you in a tabular format.

2. In the **Project Name** column, click the name of the project you want to view.

### Expected result
The **Project Details** page appears with the selected project's name as the page heading. The **Overview** tab is selected by default.

### Project visibility

TaskFlow displays projects based on your role: 

|User role	|Visible projects|
|-------|-----|
|**Administrator**|	All projects in TaskFlow.|
|**Project Manager**|	Projects they manage and projects to which they have been added as members.|
|**Team Member**|	Only projects to which they have been added as members.|

### Project details

The **Project Details** page contains the following tabs:

| Tab | Description |
|---|---|
| **Overview** | Displays the project name, description, start date, end date, project manager and status. |
| **Tasks** | Displays tasks associated with the project. |
| **Members** | Displays users added to the project. |

Archived projects are accessible in read-only mode.

### Search, filter and sort projects

On the **Projects** page, you can search, filter and sort projects using the following options:

| Functionality | Behaviour |
|---|---|
| **Search** | Search by project name using partial, case-insensitive matches. |
| **Filter** | Filter projects by status: All statuses, Active or Archived. |
| **Sort** | Sort by Project Name, Start Date or End Date in ascending or descending order. |

By default:

- The status filter is set to **Active**.
- Projects are sorted by Project Name in ascending order.

Search, filtering and sorting apply only to projects that you have permission to access.

If no accessible projects match the search or filter criteria, or no projects are available to view, the **No projects found.** message appears.

## Edit a project

### Prerequisites
Ensure that:  

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow with the Administrator or Project Manager role.
- The project you want to edit has **Active** status.
- If you are a project manager, you own the project
  you want to edit.

### To edit a project
1. In the main navigation sidebar, select **Projects**.   
    The **Projects** page appears, displaying projects accessible to you. 

2. In the **Project Name** column, click the name of the project you want to edit.  
    The **Project Details** page appears.

3. Click the **More Options** (three-dot) icon in the upper-right corner of the **Project Details** page. The **More Options** menu appears.

4. Select **Edit Project**.  
    The **Edit Project** form appears, prepopulated with the project's existing information.  

5. Modify the applicable fields as needed:  

    - In the **Project Name** field, enter the updated project name. The name must contain 3–100 characters and be unique among other active projects.
    - In the **Description** field, modify or clear the existing project description. The description must not exceed 500 characters.
    - In the **Start Date** field, select a valid start date using the date picker.
    - In the **End Date** field, select a date that is on or after the start date.

        !!!note
            Modified project dates must not cause any existing task due dates to fall outside the project duration.

    - If you are an administrator, select an active user with the Project Manager role from the **Project Manager** drop-down list.

        !!! note
            The **Project Manager** field is read-only for project managers. Only administrators can reassign project ownership.

    !!! note
        Mandatory fields cannot be cleared.

6. Click **Save Changes**.

    !!! note
        To discard unsaved changes and return to the **Project Details** page, click **Cancel**.

### Expected result

- The message **Project updated successfully.** appears.
- You return to the **Project Details** page, which
  displays the updated project information.
- The **Projects** page reflects the updated information.
- The project retains its **Active** status.
- Existing tasks, project members and task history
  are retained.

### Project editing permissions

Administrators can edit any active project.  

Project managers can edit only active projects they own.  

Team members cannot edit projects.  

The following table identifies which project fields each authorized role can edit.

|Field|	Administrator|	Project Manager (owner)|
|-----|-----|-----|
|**Project Name**|Yes|	Yes|
|**Description**|Yes|	Yes|
|**Start Date**|Yes	|Yes|
|**End Date**|Yes	|Yes|
|**Project Manager**|Yes|No|

If an administrator changes the assigned project manager:

- Project management permissions are transferred to
  the newly assigned project manager.
- The previous project manager retains viewing access
  only if they are a project member.

Archived projects are read-only and cannot be edited. An administrator must restore an archived project before it can be edited.  
Only administrators can reassign project ownership.  
Project status cannot be modified through the **Edit Project** form.

### Troubleshooting
If validation fails, the **Edit Project** form remains
open, entered values are retained and no changes
are saved.  

|Error message|	Cause|	Resolution|
|------|-------|-----|
|**Project name already exists**|	Another active project has the same name.|	Enter a project name that is unique among other active projects.|
|**This field is required.**|	A mandatory field is empty.	|Complete the required field.|
|**Project name must contain 3–100 characters.**|	Invalid project name length.|	Enter a name within the supported character limit.|
|**Description cannot exceed 500 characters.**|	Description exceeds the character limit.|	Shorten the description.|
|**Enter a valid date.**|	Invalid date value.|	Select a valid date.|
|**End date must be on or after the start date.**|	End date precedes the start date.|	Correct the project dates.|
|**Project dates conflict with existing task due dates.**|	Modified project duration excludes existing task due dates.|	Adjust the project dates to accommodate existing task due dates.|
|**Select an active project manager.**|	Selected project manager is no longer eligible.|	Select an active user with the Project Manager role.|
|**Access denied**|	Insufficient permissions.|	Contact an administrator or the project owner.|
|**Archived projects cannot be edited.**|	An attempt is made to modify an archived project.|	Ask an administrator to restore the project.|

## Archive a project

### Prerequisites

Ensure that:  

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow with the Administrator or Project Manager role.
- If you are a project manager, you own the project
  you want to archive.
- The project you want to archive has **Active** status.
- All tasks within the project have **Done** status.

### To archive a project

1. In the main navigation sidebar, select **Projects**.   
    The **Projects** page appears, displaying projects accessible to you. 
2. In the **Project Name** column, click the name of the project you want to archive.  
    The **Project Details** page appears.
3. Click the **More Options** (three-dot) icon in the upper-right corner of the **Project Details** page. The **More Options** menu appears.
4. Select **Archive Project**.  
    The **Archive Project** confirmation dialog appears.
5. Click **Archive**.

    !!! note
        To cancel the archiving operation, click **Cancel**.

### Expected result
- The message **Project archived successfully.** appears.
- To view the archived project, select **Archived** from the **Status** filter on the **Projects** page.
- The project's status changes to **Archived**.
- The project becomes read-only.
- Existing task history is retained.

!!! note
    Users cannot create or modify tasks in archived projects. Only administrators can restore archived projects.

### Troubleshooting

If the archiving operation fails, the project retains its **Active** status.

|Error message|	Cause|	Resolution|
|-----|-----|-----|
|**Project cannot be archived**|The project contains tasks with **To Do** or **In Progress** status.|Ensure all tasks have **Done** status before archiving the project.|
|**Access denied**|	Insufficient permissions.|	Contact an administrator or the project owner.|

## Restore a project

### Prerequisites

Ensure that:

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow with the **Administrator** role.
- The project you want to restore has **Archived** status.

!!! note
    The **Restore Project** option is visible only to administrators when the project has **Archived** status.

### To restore a project

1. In the main navigation sidebar, select **Projects**.
    The **Projects** page appears.
2. From the **Status** filter, select **Archived**.
3. In the **Project Name** column, click the name of the project you want to restore.
    The **Project Details** page appears.
4. Click the **More Options** (three-dot) icon in the upper-right corner of the **Project Details** page.
    The **More Options** menu appears.
5. Select **Restore Project**.
    The **Restore Project** confirmation dialog appears.
6. Click **Restore**.

    !!! note
        To cancel the restoration operation, click **Cancel**.

### Expected result

- The message **Project restored successfully.** appears.
- The project status changes from **Archived** to **Active**.
- The project appears on the **Projects** page when the **Status** filter is set to **Active**.
- Existing tasks, project members, and project history are retained.
- The project's read-only restriction is removed. Authorized users can edit project details, create new tasks and modify existing tasks based on their roles and permissions.

### Troubleshooting

If the restoration operation fails, the project retains its **Archived** status and read-only restriction. Existing project details, tasks, members and project history remain unchanged.

| Error message | Cause | Resolution |
|---|---|---|
| **An active project with the same name already exists.** | An active project has the same name as the project being restored. | Rename the conflicting active project and retry the restoration. |
| **Unable to restore the project. Please try again.** | The restoration operation failed. | Retry the restoration. |


## Related documentation
- [Task management](task-management.md)
- [Roles and permissions](../reference/roles-and-permissions.md)
- [Task lifecycle](../reference/task-lifecycle.md)