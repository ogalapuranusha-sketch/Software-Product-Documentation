# TaskFlow user roles and permissions

## Overview
TaskFlow uses role-based access control (RBAC) to determine which features and operations are available to each user.

## User roles

|Role|Responsibility|
|---|---|
|Administrator	|Manage users, configure TaskFlow, manage projects and tasks, and generate reports.|
|Project Manager|	Create projects, create and assign tasks, monitor project progress and generate reports.|
|Team Member|	View assigned projects, work on assigned tasks and update task status and add task comments.|

## Role-based access permissions

|Functionality|	Administrator	|Project Manager|	Team Member|
|---|----|---|---|
|Manage users|	Yes|	No|	No|
|Configure application|Yes|	No|No|
|Create projects|	Yes|Yes|No|
|Edit projects|	Yes|Yes|No|
|Archive projects|Yes|Yes|No|
|Create tasks	|Yes|Yes|No|
|Assign tasks|	Yes|Yes|No|
|Update assigned task status|	Yes|Yes|Yes|
|Add task comments|Yes|Yes|Yes|
|Generate reports|Yes|Yes|No|
|View assigned projects|Yes|Yes|Yes|
|Add existing users to projects|Yes|Yes|No|
|Reopen completed tasks|Yes|Yes|No|
|Restore archived projects|Yes|No|No|

## Permission scope

- Project managers can manage only the projects they own.  
- Team members can access only the projects to which they have been added.

## Access restrictions

- TaskFlow restricts access to functionality based on the user's assigned role.
- Features that require additional permissions are not displayed to unauthorized users. Attempts to access restricted functionality directly result in an **Access denied** error.
- Application roles do not automatically grant server-level access. Modifying application configuration files requires appropriate server-level permissions.
- Contact your administrator if you require additional permissions.
