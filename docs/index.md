# TaskFlow - Project and Task Management Software

!!! note "Portfolio project"
    TaskFlow is a fictional software product created for my technical writing portfolio.

## Overview
TaskFlow is a self-hosted, web-based project and task management application that provides a centralized workspace where teams can collaborate and monitor project activities. It helps streamline project management and reduce manual tracking.

## Key features
- Create projects.
- Assign tasks to team members.
- Manage team members.
- Track project progress.
- Generate reports.

## Product version
**TaskFlow version**: `2.0.0`

## Intended audience
- Administrators
- Project managers
- Team members

## Prerequisites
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
|Default application port| `8080`|
|Database| `PostgreSQL 15`|

### Client requirements
TaskFlow supports the latest two major versions of the following web browsers:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

## Quick start

### Before you begin

- Obtain the `taskflow-2.0.0.zip` installation package.
- Ensure you have permission to extract files, modify configuration files, and run Docker commands.
- Ensure that the configured application port is available. The default port is 8080.
- Ensure the `unzip` utility is installed.

To install and start using the application:  

1. Extract the installation package and navigate to the extracted directory:

    ```bash
    unzip taskflow-2.0.0.zip
    cd taskflow-2.0.0
    ```

2. Create an environment configuration file using the following command:

    ```bash
    cp .env.example .env
    ```

3. Open the `.env` file and configure the required environment variables.  

    For configuration details, see the [TaskFlow Configuration](installation-and-configuration/configuration.md) guide.


4. Start the application using the following command:
    ```bash
    docker compose up -d
    ```

5. Check the status of the application services:

    ```bash
    docker compose ps
    ```

    Verify that all required services are running. 

6. Open a web browser and navigate to `http://localhost:8080`.

    !!! note
        If you configured a different application port, replace `8080` with the configured port. To access TaskFlow from another machine, replace `localhost` with the server's IP address or hostname.

### Expected result
On first launch, TaskFlow displays the administrator account setup page.

For detailed instructions, see the following guides:

- [Install TaskFlow](installation-and-configuration/installation.md)
- [Configure TaskFlow](installation-and-configuration/configuration.md)
- [Create an administrator account](installation-and-configuration/admin-setup.md)

## Documentation contents

### Product introduction
- [Product Overview](introduction/product-overview.md)
- [Getting Started](introduction/getting-started.md)

### Installation and configuration
- [Install TaskFlow](installation-and-configuration/installation.md)
- [Configure TaskFlow](installation-and-configuration/configuration.md)
- [Create an administrator account](installation-and-configuration/admin-setup.md)

### How-to guides
- [Add a User Account](how-to-guides/add-users.md)
- [Activate a User Account](how-to-guides/activate-user-account.md)
- [Deactivate a User Account](how-to-guides/deactivate-user-account.md)

### User guides
- [Project Management](user-guides/project-management.md)
- [Task Management](user-guides/task-management.md)
- [Project Report Generation](user-guides/report-generation.md)

### References
- [Roles and Permissions](reference/roles-and-permissions.md)
- [Task Lifecycle](reference/task-lifecycle.md)

### Troubleshooting
- [Troubleshooting Guide](troubleshooting/troubleshooting.md)

### Frequently asked questions
- [FAQs](frequently-asked-questions/faqs.md)

### Release notes
- [TaskFlow 2.0.0 Release Notes](release-notes/v2.0.0.md)


## About this documentation project

TaskFlow is a fictional software product created for my 
technical writing portfolio.

This project demonstrates my skills in software product 
documentation, information architecture, task-based writing, 
technical reference documentation, and docs-as-code workflows.

**Author:** Anusha Ogalapur

**Tools and technologies:** Markdown, Git, GitHub, Visual 
Studio Code, Material for MkDocs, Mermaid, and GitHub Pages.