# TaskFlow Configuration

## Overview
This guide provides instructions for configuring TaskFlow using environment variables in the `.env` file.

## Before you begin

- Extract the TaskFlow installation package.
- Create the `.env` configuration file.
- Ensure you have permission to modify configuration files on the server.
- Ensure you have access to a text editor.

For instructions on extracting the installation package and creating the `.env` file, see the [Installation guide](installation.md).

## Configure TaskFlow
1. Navigate to the TaskFlow installation directory.
2. Open the `.env` file using a text editor such as `nano`:
    ```bash
    nano .env
    ```
3. Update the environment variables according to your deployment environment. See the [Environment variable reference](#environment-variable-reference) section for details.
4. Save and close the `.env` file.

## Environment variable reference
|Environment variable	|Default value	|Required	|Description|  
|-------|-----|----|---|
|`APP_PORT`	|`8080`|	No	|Application port|
|`APP_BASE_URL`|	`http://localhost:8080`	|Yes	|Application access URL|
|`DB_NAME`|	`taskflow`|	Yes|	Name of the PostgreSQL database used by TaskFlow.|
|`DB_USER`	|`taskflow_user`|	Yes	|Username used to connect to the database.|
|`DB_PASSWORD`|	None	|Yes|	Password associated with the database user.|
|`SESSION_TIMEOUT`|	`30`|	No	|Session timeout in minutes|
|`MAX_UPLOAD_SIZE`	|`10`|	No|	Maximum attachment size in MB|
|`SMTP_HOST`|	None|	No	|Hostname of the SMTP server used to send emails.|
|`SMTP_PORT`|	`587`|	No	|Port used to connect to the SMTP server. |

Required environment variables must have valid values. You can retain the default values where applicable.  

Optional environment variables can be configured according to your deployment requirements.

> **Warning:** Do not modify database credentials in an existing deployment without following the supported database credential update procedure.

## Apply configuration changes

If TaskFlow is already running, perform the following steps to apply configuration changes:
1. Save and close the `.env` file.
2. Run the following command from the TaskFlow installation directory to recreate the containers:

    ```bash
    docker compose up -d --force-recreate
    ```
3. Verify the container status:

    ```bash
    docker compose ps
    ```
    Ensure that all required TaskFlow containers are running.

> **Note:** Recreating the containers may temporarily interrupt application access.

## Example configuration
```dotenv
APP_PORT=8080
APP_BASE_URL=http://localhost:8080

DB_NAME=taskflow
DB_USER=taskflow_user
DB_PASSWORD=<your-secure-password>

SESSION_TIMEOUT=30
MAX_UPLOAD_SIZE=10

SMTP_HOST=
SMTP_PORT=587
```
> **Note:** Replace `<your-secure-password>` with a secure database password before starting TaskFlow.  
> **Note:** If TaskFlow is deployed on a remote server, the administrator should configure `APP_BASE_URL` using the appropriate server hostname or IP address instead of `localhost`. If you change the application port, update the URL accordingly.

## Security considerations

- Use a strong, unique database password.
- Restrict access to the `.env` file to authorized users.
- Do not commit the `.env` file to version control.
- Do not share database credentials in logs, screenshots, or support requests.
- Replace placeholder credentials before starting TaskFlow.

## Next steps

If you are configuring TaskFlow for the first time, return to the [Installation guide](installation.md) to start the application and verify the deployment.