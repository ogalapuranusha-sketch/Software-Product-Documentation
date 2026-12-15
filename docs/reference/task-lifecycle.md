# Task lifecycle in TaskFlow

## Overview
TaskFlow enables administrators, project managers and team members to update task status based on their permissions.  
Users can update task status from the **Task Details** page.  

## Task lifecycle
The following diagram illustrates the supported task status transitions in TaskFlow:

```mermaid
flowchart LR
    A[To Do] --> B[In Progress]
    B --> C[Done]
    C -->|Reopen completed task <br>Administrators and authorized project managers only| B

    style A fill:#1f2937,stroke:#9ca3af,color:#ffffff
    style B fill:#172554,stroke:#3b82f6,color:#ffffff
    style C fill:#052e16,stroke:#22c55e,color:#ffffff
```

### Allowed status transitions

|Current status|Allowed new status|
|-----|-----|
|To Do|	In Progress|
|In Progress|Done|
|Done|In Progress (administrators and authorized project managers only)|

## Permission scope

- Administrators can update the status of all tasks in active projects.
- Project managers can update task status only in active projects
  they own.
- Team members can update the status of tasks assigned to them
  in active projects, but cannot reopen completed tasks.
- Only administrators and authorized project managers can reopen
  completed tasks.

## Lifecycle restrictions

- Users cannot directly move a task from **To Do** to **Done**.
- Users cannot update task status in archived projects.

## Related documentation

- [Task management user guide](../user-guides/task-management.md)
