# 06-Daily-Task-Manager.md (Part 2)

# Smart Lists

Smart Lists are automatically generated collections that organize tasks based on predefined rules.

Users cannot manually edit Smart Lists, but they update dynamically as task data changes.

---

## Default Smart Lists

### Inbox

Contains:

* Newly created tasks
* Unassigned tasks

---

### Today

Contains:

* Tasks due today
* Overdue tasks

---

### Upcoming

Contains:

* Tasks due within the next 30 days

---

### Completed

Contains:

* Finished tasks

---

### Overdue

Contains:

* All incomplete tasks with past due dates

---

### High Priority

Contains:

* High priority tasks
* Urgent priority tasks

---

### Recently Added

Contains:

* Tasks created during the past seven days

---

### Archived

Contains:

* Archived tasks

Archived tasks do not appear in search results unless enabled.

---

# Search

Search should be available from:

* Toolbar
* Global Search
* Command Palette

Search fields:

* Title
* Description
* Tags
* Project
* Category

Search updates instantly while typing.

---

# Filters

Supported filters:

* Status
* Priority
* Category
* Project
* Tags
* Due Date
* Has Reminder
* Has Attachments
* Archived
* Completed

Multiple filters may be combined.

---

# Sorting

Supported sorting:

* Due Date
* Creation Date
* Updated Date
* Alphabetical
* Priority
* Completion Status
* Project

Ascending and descending order should be supported.

---

# View Modes

Users may switch between multiple layouts.

---

## List View

Default view.

Displays detailed task cards.

Best for daily task management.

---

## Kanban View

Columns:

* Pending
* In Progress
* Completed
* Cancelled

Users drag tasks between columns.

Status updates automatically.

---

## Calendar View

Displays tasks on a monthly calendar.

Features:

* Daily indicators
* Drag task to another day
* Click date to create task
* Jump to Today
* Month navigation

---

## Timeline View

Displays tasks chronologically.

Useful for planning projects.

Supports zoom levels:

* Day
* Week
* Month

---

# Bulk Actions

Users may select multiple tasks.

Supported operations:

* Complete
* Delete
* Archive
* Change Priority
* Change Category
* Change Project
* Add Tags
* Remove Tags
* Duplicate
* Export

---

# Context Menu

Right-click actions:

* Open
* Edit
* Complete
* Duplicate
* Pin
* Archive
* Export
* Delete

Destructive actions require confirmation.

---

# Productivity Analytics

Analytics dashboard displays:

* Tasks created today
* Tasks completed today
* Weekly completion rate
* Monthly completion rate
* Average completion time
* Active projects
* Category distribution
* Priority distribution

Charts should update automatically.

---

# Progress Indicators

Project progress:

Calculated from completed tasks.

Task progress:

Calculated from completed subtasks.

Daily completion:

Displayed on Dashboard and Task Manager.

---

# Notifications

Desktop reminders support:

* Due soon
* Overdue
* Daily summary
* Missed reminders
* Recurring task reminders

Notification actions:

* Complete
* Snooze
* Open Task

---

# Snooze Options

Users may postpone reminders by:

* 5 minutes
* 10 minutes
* 15 minutes
* 30 minutes
* 1 hour
* Tomorrow

---

# Keyboard Shortcuts

| Shortcut | Action               |
| -------- | -------------------- |
| Ctrl + T | New Task             |
| Ctrl + F | Search Tasks         |
| Ctrl + E | Edit Selected Task   |
| Delete   | Delete Selected Task |
| Ctrl + D | Duplicate Task       |
| Ctrl + A | Select All           |
| Space    | Complete Task        |
| Enter    | Open Task            |
| Esc      | Close Dialog         |

---

# Import

Supported formats:

* JSON
* CSV

Import process:

1. Validate file
2. Preview imported tasks
3. Detect duplicates
4. Confirm import
5. Save tasks

---

# Export

Supported formats:

* JSON
* CSV
* Markdown

Users may export:

* Selected tasks
* Current filter
* Entire task database

---

# Flutter local persistence Schema

Storage Key:

```text
ph_tasks
```

Structure:

```json
{
  "version": 1,
  "tasks": [],
  "projects": [],
  "categories": [],
  "tags": []
}
```

---

# Auto Save

Changes trigger immediate persistence.

Operations that auto-save:

* Create
* Edit
* Delete
* Complete
* Archive
* Reorder
* Drag & Drop
* Bulk Edit

No explicit save button is required after changes.

---

# Error Handling

The module must gracefully handle:

* Corrupted Flutter local persistence
* Missing task IDs
* Invalid dates
* Duplicate IDs
* Empty titles
* Failed imports

Users should receive clear recovery options.

---

# Edge Cases

Support the following scenarios:

* Task without due date
* Task without category
* Task without project
* Empty tag list
* Thousands of tasks
* Leap year dates
* Time zone changes
* Recurring task across daylight saving transitions
* Long task titles
* Large descriptions

The application should remain responsive in all cases.

---

# Performance Targets

* Load 10,000 tasks in under 500ms
* Search results under 50ms
* Filter changes under 50ms
* Drag-and-drop at 60 FPS
* Bulk actions under 250ms for 1,000 selected tasks

---

# Acceptance Criteria

The Daily Task Manager is complete when:

* Users can create, edit, duplicate, archive, and delete tasks.
* Projects, categories, tags, and priorities are fully supported.
* Smart Lists update automatically.
* List, Kanban, Calendar, and Timeline views function correctly.
* Search and filters return accurate results instantly.
* Desktop reminders work reliably.
* Import and export support the defined formats.
* All data persists in Flutter local persistence.
* Keyboard shortcuts work consistently.
* Accessibility requirements are satisfied.
* Performance targets are met on supported desktop platforms.
