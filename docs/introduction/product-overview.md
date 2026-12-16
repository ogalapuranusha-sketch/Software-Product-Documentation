# TaskFlow Overview

## About TaskFlow
TaskFlow is a web-based project management application that enables organizations to create projects, assign tasks, manage team members, track project progress and generate reports.  
TaskFlow is a self-hosted application that organizations deploy on their servers and access through supported web browsers.

## Key Benefits

- Centralize project and task management.
- Improve team collaboration.
- Track task ownership, deadlines and progress.
- Control access using role-based permissions.
- Generate project performance reports.
- Reduce manual project tracking.

## Target Audience

- Administrators
- Project managers
- Team members

## Product Components

TaskFlow includes the following product components:

- **User management**: Enables administrators to manage user accounts and roles.
- **Project management**: Enables authorized users to create, edit, archive, and manage projects.
- **Task management**: Enables users to create, assign, track, and update tasks based on their permissions.
- **Project report generation**: Enables authorized users to generate reports and monitor project performance.

## Core Concepts

- **Project**: A workspace that organizes related tasks and team members to achieve a common objective.
- **Task**: A unit of work within a project.
- **Team member**: A user who participates in project activities.
- **Task assignee**: The user responsible for completing a task.
- **Task status**: The current stage of a task.  
    - The initial task status is **To Do**.  
    - Newly created tasks have the **To Do** status.  
    - A task progresses from **To Do** to **In Progress** and then to **Done**.  
    - A completed task can be reopened by changing its status from **Done** to **In Progress**.

        ```mermaid
        stateDiagram-v2
            [*] --> ToDo
            state "To Do" as ToDo
            state "In Progress" as InProgress
            ToDo --> InProgress
            InProgress --> Done
            Done --> InProgress: Reopen
        ```

- **Due date**: The deadline for completing a task.
- **Project report**: A summary of project performance metrics, including total tasks, completed tasks, pending tasks, overdue tasks, and completion percentage.

## User Roles and Permissions

The following table describes the responsibility of each user role.

|Role| Responsibility|
|---|--|
|Administrator|Manages application configuration and user accounts. |
|Project Manager|Manages projects, assigns tasks, and monitors project progress.|
|Team member|Works on assigned tasks, updates task status, and collaborates with other team members.|

The following table describes the permissions associated with each user role.

|Functionality| Administrator| Project Manager| Team member|
|---|---|---|----|
|Manage users|Yes|No|No|
|Configure application| Yes|No|No|
|Create projects|Yes|Yes|No|
|Edit projects|Yes|Yes|No|
|Archive projects|Yes|Yes|No|
|Create tasks|Yes|Yes|No|
|Assign tasks|Yes|Yes|No|
|Update assigned task status|Yes|Yes|Yes|
|Add task comments|Yes|Yes|Yes|
|Generate reports|Yes|Yes|No|
|View assigned tasks|Yes|Yes|Yes|

Project managers can manage only the projects they own. Team members can access projects to which they have been added.

## How TaskFlow Works

1. **Application setup:** The administrator configures the application and creates user accounts.

2. **Project creation:** Administrators or project managers create projects and add team members.

3. **Task management:** Authorized users create tasks within projects and assign them to team members.

4. **Progress tracking:** Team members update task statuses, enabling project managers to monitor project progress.

5. **Reporting:** Authorized users generate project reports to evaluate task completion and project performance.


## Documentation Contents

- [Getting Started](getting-started.md) – Learn how to set up and start using TaskFlow.
- [Install Taskflow](../installation-and-configuration/installation.md) - Learn how to install TaskFlow.
- [Configure TaskFlow](../installation-and-configuration/configuration.md) - Learn how to configure TaskFlow using environment variables.
- [Create an administrator account](../installation-and-configuration/admin-setup.md)- Learn how to set up an initial administrator account in TaskFlow.
- [README](../index.md) – View the project introduction and quick start instructions.
