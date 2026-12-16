# Getting Started with TaskFlow

## Overview
TaskFlow enables organizations to streamline the project management by providing a centralized workspace where teams can collaborate and monitor project activities. This guide walks you through setting up an administrator account, adding users and creating your first project.

## Before you begin
Make sure your environment meets the following system requirements before installing TaskFlow.

### Server requirements
|Component|Minimum requirement|
|---|---|
|Operating system| `Ubuntu 22.04 LTS` or later|
|Processor| 2 CPU cores|
|RAM| 4 GB|
|Available storage| 20 GB|
|Docker Engine| `24.0` or later|
|Docker Compose| `2.20` or later|
|Network port| `8080`|
|Database| `PostgreSQL 15`|

### Client requirements
TaskFlow supports the latest two major versions of the following web browsers:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

### Installation prerequisites
- Obtain the `taskflow-2.0.0.zip` installation package.
- Ensure you have the required server permissions.
- Ensure the `unzip` utility is installed.

## Install TaskFlow
To install and access TaskFlow:  

1. Open a terminal on the server and navigate to the directory containing the installation package.

2. Extract the installation package and navigate to the extracted directory:

    ```bash
    unzip taskflow-2.0.0.zip
    cd taskflow-2.0.0
    ```

3. Create an environment configuration file using the following command:

    ```bash
    cp .env.example .env
    ```

4. Open the `.env` file and configure the following environment variables:  

    |Environment variable	|Default value	|Required	|Description|  
    |-------|-----|----|---|
    |`APP_PORT`	|`8080`|	No	|Application port|
    |`APP_BASE_URL`|	`http://localhost:8080`	|Yes	|Application access URL|
    |`DB_NAME`|	`taskflow`|	Yes|	Database name|
    |`DB_USER`	|`taskflow_user`|	Yes	|Database username|
    |`DB_PASSWORD`|	None	|Yes|	Database password|
    |`SESSION_TIMEOUT`|	`30`|	No	|Session timeout in minutes|
    |`MAX_UPLOAD_SIZE`	|`10`|	No|	Maximum attachment size in MB|
    |`SMTP_HOST`|	None|	No	|Email server hostname|
    |`SMTP_PORT`|	`587`|	No	|Email server port |

    !!! note
        "Updating environment variables" - If you modify the `.env` file after installation, recreate the containers using the following command:  
            ```bash
            docker compose up -d --force-recreate
            ``` 

5. Start the application using the following command:
    ```bash
    docker compose up -d
    ```

6. Verify that all required services are running.
    ```bash
    docker compose ps
    ```

7. Open a web browser and navigate to the application URL configured during installation. By default, TaskFlow is accessible at `http://localhost:8080` when using a browser on the server.

    !!! note
        To access TaskFlow from another machine, replace `localhost` with the server's IP address or hostname.  

On first launch, the application displays the administrator account setup page. 

## Create an administrator account
When you launch TaskFlow for the first time, the administrator account setup page appears.  
Create the initial administrator account to access TaskFlow and manage the application. 

For detailed instructions, including mandatory fields and password requirements, visit [Administrator account setup guide](../installation-and-configuration/admin-setup.md).

After successfully creating the account, you are redirected to the login page.

## Add users
Only users with the Administrator role can create new user accounts.

1. Sign in to TaskFlow.
2. In the left navigation pane, select **Settings**.
3. Select **User Management**.
4. Click **Add User**.  
    The **Add User** dialog box opens.
5. Complete the following mandatory fields:

    - In the **Full Name** field, enter the user's full name (2-100 characters).
    - In the **Email Address** field, enter a valid and unique email address of the user.
    - From the **Role** drop-down list, select Administrator, Project Manager, or Team Member.
6. Click **Add User**.

TaskFlow sends an invitation email to the user.  

For detailed instructions on how to add users in TaskFlow, visit the [Add User Account Guide](../how-to-guides/add-users.md) section.

## Create your first project
Only users with the Administrator or Project Manager role can create projects.
Ensure that at least one active user with the Project Manager role exists in TaskFlow.
To create your first project:

1. Select **Projects** from the left navigation pane.
2. Click **Create Project** in the upper-right corner of the **Projects** page. The **Create Project** dialog box opens.
3. Complete the following mandatory fields:

    - In the **Project Name** field, enter the project name (3-100 characters) that is unique among active projects.
    - In the **Start Date** field, enter a valid start date.
    - In the **End Date** field, enter the project end date that is on or after the start date.
    - In the **Project Manager** field, enter the name of the project manager, who is an active user with the Project Manager role.  
4. In the **Description** field, optionally enter a project description details (up to 500 characters).
5. Click **Create Project**.

## Troubleshooting
|Error message|	Possible cause|Resolution|
|---|---|---|
|Unable to connect to database|	Incorrect database configuration|Verify the database configuration in the .env file.|
|Port already in use	|Another application is using port 8080|Configure an available port and update the application access configuration as required.|
|Invalid email or password|	Incorrect login credentials|Verify your email address and password, and try again.|
|Invitation link expired|	Link is older than 24 hours|Contact your administrator for a new invitation.|
|Project name already exists	|Duplicate active project name| Enter a unique project name.|
|Access denied	|Insufficient user permissions| Verify that your assigned role has permission to perform the action.|
|Unable to send invitation email|	SMTP configuration issue| Verify the SMTP configuration.|

## Expected Result
TaskFlow is installed and running successfully.  
The administrator account is configured, user accounts are created, and the first project is available in the application.  
Users can sign in and access TaskFlow functionality based on their assigned roles and permissions.

## Next steps

After setting up TaskFlow and logging in, explore the following
guides based on your role and responsibilities:

- [Roles and permissions](../reference/roles-and-permissions.md): Understand user roles, permissions, and access restrictions.
- [Add users to TaskFlow](../how-to-guides/add-users.md): Create user accounts and assign roles.
- [Project management](../user-guides/project-management.md): Create, view, and manage projects.
- [Task management](../user-guides/task-management.md): Create, assign, and manage tasks.
- [Project report generation](../user-guides/report-generation.md): Generate, view, and export project reports.

For additional assistance, see the
[FAQs](../frequently-asked-questions/faqs.md) and
[Troubleshooting guide](../troubleshooting/troubleshooting.md).
