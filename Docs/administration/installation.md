# TaskFlow Installation Guide

## Overview
This guide provides instructions for installing TaskFlow on a server using Docker Compose.

## Prerequisites
Make sure your environment meets the following system requirements before installing TaskFlow.

### Server requirements
|Component|Minimum requirement|
|---|---|
|Operating system| `Ubuntu 22.04 LTS` or later|
|CPU| 2 CPU cores|
|RAM| 4 GB|
|Available disk space| 20 GB|
|Docker Engine| `24.0` or later|
|Docker Compose| `2.20` or later|
|Application port| `8080`|
|Database| `PostgreSQL 15`|

### Client requirements
TaskFlow supports the latest two major versions of the following web browsers:
- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

### Installation prerequisites
- Obtain the `taskflow-2.0.0.zip` installation package.
- Ensure port `8080` or the configured application port is available.
- Ensure you have permission to extract files, modify configuration files and run Docker commands on the server.
- Ensure you have access to a terminal.
- Ensure the `unzip` utility is installed.

## Install TaskFlow
1. **Extract the installation package**.
    - Extract the installation package and navigate to the TaskFlow installation directory:

        ```bash
        unzip taskflow-2.0.0.zip
        cd taskflow-2.0.0
        ```

2. **Create the configuration file**.
    - Create the `.env` configuration file by copying the `.env example` template:
        ```bash
        cp .env.example .env
        ```

3. **Update environment variables**.
    - Open the `.env` file using a text editor, such as `nano`:
        ```bash
        nano .env
        ```
        Update the required environment variables according to your deployment environment.  
        Save and close the `.env` file.  
        For detailed configuration information, see the [Configuration guide](configuration.md).

4. **Start the application**.
    - Start the TaskFlow services in detached mode:
        ```bash
        docker compose up -d
        ```
5. **Verify container status**.
    - Run the following command to check the container status:
        ```bash
        docker compose ps
        ```
        Ensure that all required TaskFlow containers are running.
6. **Access TaskFlow**.
    - Open a supported web browser and navigate to the following default application URL:
        ```text
        http://localhost:8080
        ```
    For remote access, replace `localhost` with the server IP address or hostname. If you changed the default application port, use the configured port.

## Expected result
On first launch, **TaskFlow** displays the administrator account setup page.

## Next steps
After installing TaskFlow, complete the initial administrator account setup.  
For instructions, see the [Administrator Account Setup guide](admin-setup.md).