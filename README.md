# TaskFlow - Project and Task Management Software
## Overview
TaskFlow is a project and task management application that provides a centralized workspace where teams can collaborate and monitor project activities. It helps streamline project management and reduce manual tracking.

## Key Features
- Create projects.
- Assign tasks to team members.
- Manage team members.
- Track project progress.
- Generate reports.

## Product Version
**TaskFlow version**: `2.0.0`

## Intended Audience
- Administrators
- Project managers
- Team members

## Prerequisites
Make sure your environment meets the following system requirements before installing TaskFlow.

### Server Requirements
|Component|Minimum Requirement|
|---|---|
|Operating system| `Ubuntu 22.04 LTS` or later|
|Processor| `2 CPU cores`|
|RAM| `4 GB`|
|Available storage| `20 GB`|
|Docker Engine| `24.0` or later|
|Docker Compose| `2.20` or later|
|Network port| `8080`|
|Database| `PostgreSQL 15`|

### Client Requirements
TaskFlow supports the latest two major versions of the following web browsers:
- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

## Quick Start

### Before you begin

- Obtain the `taskflow-2.0.0.zip` installation package.
- Ensure you have the required server permissions.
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
For configuration details, see the [Getting Started](docs/getting-started.md) guide.


4. Start the application using the following command:
    ```bash
    docker compose up -d
    ```

5. Verify that the application services are running:
    ```bash
    docker compose ps
    ```
    Ensure that all required services have a running status.
6. Open a web browser and navigate to `http://localhost:8080`.

    > **Note**: To access TaskFlow from another machine, replace `localhost` with the server's IP address or hostname.  

For detailed installation and configuration instructions, see the [Getting Started](docs/getting-started.md) guide.

### Expected Result
On first launch, TaskFlow displays the administrator account setup page.

## Documentation Contents
- [Product Overview](docs/product-overview.md)
- [Getting Started](docs/getting-started.md)