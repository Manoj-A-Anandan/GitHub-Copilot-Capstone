Source: EPMCDMETST-72039   Extracted: 2026-12-01   Method: pasted Jira issue fallback

## User Story

As a person managing daily tasks,

I want to assign an optional due date to a task and identify when it becomes overdue,

So that I can prioritize upcoming work, track deadlines, and avoid missing important tasks.

## Background

Daylight ToDo currently allows users to create, complete, delete, and filter tasks. However, it does not support due dates or deadline tracking.

Introducing optional due dates will improve task management by allowing users to plan activities around deadlines while keeping task creation simple for users who do not need deadlines.

The application should also visually distinguish overdue tasks without affecting existing task management functionality.

## 2. Acceptance Criteria

AC1 – Add an Optional Due Date

Given I am creating a new task,

When I select a due date and submit the task,

Then the task should be saved with the selected due date.

AC2 – Allow Tasks Without Due Dates

Given I am creating a new task,

When I submit the task without selecting a due date,

Then the task should be saved successfully without a due date,

And no due-date label should be displayed.

AC3 – Display the Due Date

Given a task has an assigned due date,

When I view the task in the task list,

Then the due date should be displayed in a consistent, readable format (DD MMM YYYY).

AC4 – Identify Overdue Tasks

Given a task has a due date earlier than the current local calendar date,

And the task is incomplete,

When I view the task list,

Then the task should be visibly marked as overdue.

AC5 – Do Not Mark Completed Tasks as Overdue

Given a task has a due date earlier than the current local calendar date,

And the task is completed,

When I view the task list,

Then the task should not be marked as overdue.

AC6 – Handle Tasks Due Today

Given a task has a due date equal to the current local calendar date,

When I view the task list,

Then the task should not be marked as overdue.

AC7 – Persist Due Dates

Given I have created a task with a due date,

When I reload or reopen the application,

Then the task and its assigned due date should remain available.

AC8 – Preserve Existing Functionality

Given tasks have been created with or without due dates,

When I use task completion, deletion, or the All, To do, and Done filters,

Then all existing controls should continue to function correctly.

AC9 – Maintain Existing Task Compatibility

Given tasks were created before the due-date feature was introduced,

When I open the application,

Then those tasks should remain available without requiring a due date,

And no existing task data should be lost.

## 3. Functional Scope

The feature includes:

- Adding an optional date input to the task creation interface.
- Allowing users to save tasks with or without due dates.
- Storing due dates alongside task information in browser local storage.
- Displaying assigned due dates in the task list.
- Visually identifying overdue incomplete tasks.
- Excluding completed tasks from overdue identification.
- Maintaining compatibility with existing tasks and functionality.

## 4. Out of Scope

The following features are not included:

- Due-date notifications or reminders.
- Recurring tasks.
- Editing or changing due dates after task creation.
- Calendar integration.
- Email or push notifications.
- Advanced deadline-based filtering or sorting.

## 5. Definition of Done

- All acceptance criteria are implemented and pass validation.
- Users can create tasks with optional due dates.
- Tasks without due dates continue to work as before.
- Due dates are displayed in a consistent and readable format.
- Overdue status is correctly calculated using the local calendar date.
- Completed tasks are never marked as overdue.
- Due dates persist after application reload.
- Existing task data remains compatible.
- All, To do, and Done filters continue to work correctly.
- Task completion and deletion functionality remain unaffected.
- The interface is usable on desktop and mobile devices.
- Functional, regression, and boundary test scenarios are validated.

## 6. Dependencies

- Existing task creation functionality.
- Browser local storage implementation.
- Existing task completion and filtering logic.
- Task list user interface.

## 7. Business Value

This enhancement improves the usefulness of Daylight ToDo by introducing deadline awareness without making task creation mandatory or complicated.

Users can better prioritize work, identify missed deadlines, and maintain visibility into upcoming responsibilities while continuing to use the existing task management experience.

## 8. Design Clarifications

- The overdue indicator should use a visually distinguishable badge or label with sufficient contrast and accessible text. The exact visual styling can be decided by the Architecture Designer based on the existing UI.
- Changing an existing task's due date is out of scope.
- Advanced deadline sorting and filtering are out of scope and may be considered in a future enhancement.

## Intake Notes

Lost images, embedded tables, or other content: Not Found
