# Frequently asked questions (FAQs)

## Overview

This document answers frequently asked questions about TaskFlow's functionality, role-based permissions, and restrictions.

## TaskFlow configuration

### Can a project manager configure the TaskFlow application?

No. Only administrators can configure the TaskFlow application.


## User management

### Who can create user accounts in TaskFlow?

Only administrators can create user accounts in TaskFlow.

### How do users activate their accounts in TaskFlow?

Users activate their accounts by opening a valid activation
link and setting their password.

For detailed instructions, see
[Activate a user account](../how-to-guides/activate-user-account.md).

### How long is an invitation link valid in TaskFlow?

An invitation link is valid for 24 hours.  
After this period, it expires and cannot be used to activate an account.


## Project management

### Can two active projects have the same name?

No. Project names must be unique among active projects in TaskFlow.

### Who can create, edit or archive projects in TaskFlow?

Only administrators and project managers can create, edit or archive projects in TaskFlow.  
Project managers can edit or archive only projects they own.

### Can project managers manage projects they do not own?

No. Project managers can manage only the projects they own.

### Which projects can team members access?

Team members can access only the projects to which they have been added.

### Can a project with incomplete tasks be archived?

No. All tasks must be completed before archiving a project.

### Can users create or modify tasks in an archived project?

No. Archived projects are read-only, and users cannot create or modify tasks within them.

### Who can restore archived projects?

Only administrators can restore archived projects.

## Task management

### Can a team member create or assign tasks in TaskFlow?

No. Only administrators and project managers can create and assign tasks.
Project managers can perform these operations only in projects they own.

### Who can update task status in TaskFlow?

Administrators, project managers and team members can update task status.

Project managers can update task status in projects they own.
Team members can update the status of tasks assigned to them,
but cannot reopen completed tasks.

### Can users move a task directly from To Do to Done?

No. TaskFlow does not support direct transitions from **To Do** to **Done**.

The following table lists the supported status transitions:

|Current status|Allowed new status|
|----|-----|
|To Do|	In Progress|
|In Progress|	Done|
|Done|	In Progress (administrators and authorized project managers only) |

### Can team members reopen completed tasks?

No. Only administrators and authorized project managers can reopen completed tasks.

### Can a task be created without an assignee?

Yes. The **Assignee** field is optional when creating a task.

### What is the initial status of a newly created task?

Newly created task has **To Do** status by default.

### Which attachment formats does TaskFlow support?

TaskFlow supports PDF, PNG, JPG and DOCX file formats for task attachments.

## Report generation

### Can a team member generate a project report in TaskFlow?

No. Only administrators and project managers can generate project reports.
Project managers can generate reports only for projects they own.

### Who can view generated project reports in TaskFlow?

Administrators can view reports for all projects.  
Project managers can view reports only for projects they own.  
Team members cannot view project reports within TaskFlow.

### What file formats are supported for report exports?

Reports can be exported in CSV and PDF formats.

### What is the maximum supported reporting date range?

The maximum supported reporting date range is 90 days.
