# Generate a project report

## Overview
This guide describes how to generate and export a project report.

## Prerequisites

Ensure that:  

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow with the **Administrator** or **Project Manager** role.

    !!! note
        Project managers can generate reports only for projects they own.

## To generate a project report

1. In the main navigation sidebar, select **Reports**.
2. From the **Reports** submenu, select **Project Report**.  
   The **Project Report** page appears.
3. In the **Project Report** form, complete the following fields:
    - **Project**: Select a project from the drop-down list.
    - **Start Date**: Select a valid date using the date picker.
    - **End Date**: Select a valid date that is on or after the start date using the date picker.

    !!! note
        Both dates must fall within the selected project's start and end dates. Future dates are not permitted. The maximum supported reporting date range is 90 days.

4. Click **Generate Report**.

### Expected result

- The generated report is displayed in the **Report Summary** section of the **Project Report** page.
- The report displays the following metrics:
    - Total Tasks
    - Completed Tasks
    - Pending Tasks
    - Overdue Tasks
    - Completion Percentage
- The selected project and date range are retained and remain editable.
- The **Export CSV** and **Export PDF** buttons become available.

### Troubleshooting

If report generation fails, the relevant error message appears and
the user remains on the **Project Report** page. The selected field
values are retained, and no new report is generated. Resolve the
error and retry report generation.

| Error message | Cause | Resolution |
|---|---|---|
| **This field is required.** | A mandatory field is left empty. | Complete all mandatory fields. |
| **End date must be on or after the start date.** | The selected end date precedes the start date. | Select an end date that is on or after the start date. |
| **Selected dates must be within the project duration.** | One or both selected dates fall outside the project's start and end dates. | Select dates within the project duration. |
| **Future dates are not permitted.** | The selected start date or end date is in the future. | Select dates that are on or before the current date. |
| **Report date range exceeded** | The selected date range exceeds 90 days. | Adjust the start date or end date so that the selected date range does not exceed 90 days. |
| **Access denied** | The logged-in user has insufficient permissions to generate the report for the selected project. | Contact an administrator or the project manager who owns the project. |
| **Unable to generate report. Please try again.** | The report generation operation failed. | Retry report generation. |

## Export a project report

### Prerequisites

Ensure that:  

- TaskFlow is installed and running on your server.
- You can access TaskFlow through a supported web browser.
- You are logged in to TaskFlow with the **Administrator** or **Project Manager** role.

    !!! note
        Project managers can generate reports only for projects they own.

- A project report must have been successfully generated.

### To export a project report

1. In the main navigation sidebar, select **Reports**.
2. From the **Reports** submenu, select **Project Report**.  
   The **Project Report** page appears.
3. In the **Report Summary** section, click **Export CSV** or **Export PDF**, depending on the required file format.

### Expected result

- The report is downloaded through the browser in the selected file format.
- The user remains on the Project Report page.
- The generated report and selected field values remain unchanged.
- The file is either downloaded automatically or the browser prompts the user to select a download location, depending on the browser settings.

### Troubleshooting

If the report export fails, the relevant error message appears
and no new file is downloaded successfully. The generated report
remains available on the **Project Report** page. Resolve the
error and retry the export without regenerating the report.

| Error message | Cause | Resolution |
|---|---|---|
| **Access denied** | The logged-in user has insufficient permissions to export the project report. | Contact an administrator or the project manager who owns the project. |
| **Unable to export report. Please try again.** | The report export operation failed. | Retry the report export. |

!!! note
    Large report exports may take up to 60 seconds.

## Related documentation

- [Project management](project-management.md)
- [Task management](task-management.md)
- [Roles and permissions](../reference/roles-and-permissions.md)
- [Task lifecycle](../reference/task-lifecycle.md)
