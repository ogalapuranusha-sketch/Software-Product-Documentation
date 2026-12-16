# TaskFlow troubleshooting guide

## Overview

This guide provides solutions to common issues encountered while installing, configuring and using TaskFlow.

## Installation and configuration

### Unable to connect to database

**Error message:** Unable to connect to database

**Cause:** Incorrect database configuration.

**Resolution:**

1. Navigate to the TaskFlow installation directory.
2. Open the `.env` configuration file.
3. Verify the following environment variables:
    - `DB_NAME`
    - `DB_USER`
    - `DB_PASSWORD`
4. Correct any incorrect values.
5. Save and close the configuration file.
6. Recreate the containers to apply the changes:

    ```bash
    docker compose up -d --force-recreate
    ```

### Port already in use

**Error message:** Port already in use

**Cause:** Another application is using port 8080.

**Resolution:**

Stop the application using port 8080, if it is safe to do so, and retry starting TaskFlow.

Alternatively, configure a different available port:

1. Open the `.env` configuration file.
2. Set `APP_PORT` to an available port.
3. Update `APP_BASE_URL` to reflect the configured port.
4. Save and close the configuration file.
5. Recreate the containers:

    ```bash
    docker compose up -d --force-recreate
    ```

## Login and account activation

### Invalid email or password

**Error message:** Invalid email or password

**Cause:** Incorrect login credentials.

**Resolution:** Verify your email address and password, and try again.

### Invitation link expired

**Error message:** Invitation link expired

**Cause:** The invitation link is older than 24 hours.

**Resolution:** Contact your administrator for a new invitation.

## User management

### Unable to send invitation email

**Error message:** Unable to send invitation email

**Cause:** Incorrect SMTP configuration.

**Resolution:**

1. Open the `.env` configuration file.
2. Verify the following environment variables:
    - `SMTP_HOST`
    - `SMTP_PORT`
3. Correct any incorrect values.
4. Save and close the configuration file.
5. If the configuration was modified, recreate the containers:

    ```bash
    docker compose up -d --force-recreate
    ```
6. Retry sending the invitation email.

## Project management

### Project name already exists

**Error message:** Project name already exists

**Cause:** Another active project has the same name.

**Resolution:** Enter a project name that is unique among other active projects.

### Project cannot be archived

**Error message:** Project cannot be archived

**Cause:** The project contains tasks with **To Do** or **In Progress** status.

**Resolution:** Ensure all tasks have **Done** status before archiving the project.

## Task management

### Invalid task due date

**Error message:** Invalid task due date

**Cause:** The selected due date falls outside the project duration.

**Resolution:** Select a date within the project start and end dates.

### File size exceeds allowed limit

**Error message:** File size exceeds allowed limit

**Cause:** An attachment exceeds the configured maximum file size.

**Resolution:** Reduce the file size or select a smaller file.

### Unsupported file format

**Error message:** Unsupported file format

**Cause:** The selected attachment has an unsupported file format.

**Resolution:** Select a PDF, PNG, JPG or DOCX file.

### Invalid status transition

**Error message:** Invalid status transition

**Cause:** The selected status transition is not permitted for the task's current status.

**Resolution:** Close the **Update Task Status** dialog, refresh the **Task Details** page and retry the update using a permitted status transition.

## Report generation

### Report date range exceeded

**Error message:** Report date range exceeded

**Cause:** The selected date range exceeds 90 days.

**Resolution:** Adjust the start date or end date so that the selected date range does not exceed 90 days.

## Access and permissions

### Access denied

**Error message:** Access denied

**Cause:** The logged-in user has insufficient permissions to perform the requested operation.

**Resolution:** Verify that your role and project access permissions allow the requested operation. Contact an administrator if additional permissions are required.

For more information, see
[Roles and permissions](../reference/roles-and-permissions.md).

## Related documentation

- [Installation guide](../installation-and-configuration/installation.md)
- [Configuration guide](../installation-and-configuration/configuration.md)
- [Roles and permissions](../reference/roles-and-permissions.md)
- [Task lifecycle](../reference/task-lifecycle.md)