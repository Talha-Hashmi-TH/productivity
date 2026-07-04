# 05-Dashboard.md

# Dashboard Module

## Overview

The Dashboard is the central workspace of Productivity Hub. It provides a comprehensive overview of the user's day, recent activity, and quick access to every major feature.

The dashboard should eliminate unnecessary navigation by surfacing the most relevant information immediately after launch.

---

# Objectives

The Dashboard should allow users to:

* View today's workload
* Monitor productivity
* Access recent content
* Launch common actions
* Track personal progress
* Customize their workspace

---

# Design Principles

The dashboard must be:

* Clean
* Fast
* Customizable
* Information-rich
* Visually balanced

Avoid overwhelming the user with too much information.

---

# Default Layout

```text
┌──────────────────────────────────────────────────────────────┐
│ Top Toolbar                                                  │
├──────────────────────────────────────────────────────────────┤
│ Welcome Card        │ Today's Progress                       │
├─────────────────────┼────────────────────────────────────────┤
│ Quick Actions       │ Calendar                               │
├─────────────────────┼────────────────────────────────────────┤
│ Today's Tasks       │ Recent Notes                           │
├─────────────────────┼────────────────────────────────────────┤
│ Browser Activity    │ Brain Games                            │
├─────────────────────┼────────────────────────────────────────┤
│ QR History          │ Productivity Statistics                │
└──────────────────────────────────────────────────────────────┘
```

---

# Dashboard Sections

## 1. Welcome Card

Displays:

* Greeting based on time
* User's name (optional)
* Current date
* Current day
* Productivity quote

Example:

> Good Morning!

Friday, July 3

"Small progress is still progress."

---

# 2. Quick Actions

Large action buttons:

* New Task
* New Note
* Open Browser
* Generate QR
* Play Brain Game
* Search Everything

Buttons include:

* Icon
* Label
* Hover animation
* Keyboard shortcut tooltip

---

# 3. Today's Tasks Widget

Displays:

* Tasks due today
* Overdue tasks
* High-priority tasks

Information shown:

* Title
* Priority
* Due time
* Completion checkbox

Quick actions:

* Mark complete
* Edit
* Open task

Maximum visible:

8 tasks

Button:

"View All"

---

# 4. Calendar Widget

Monthly calendar view.

Features:

* Current date highlight
* Task indicators
* Note indicators
* Upcoming deadlines
* Today shortcut

Future versions may integrate external calendars.

---

# 5. Recent Notes

Displays the latest edited notes.

Each card includes:

* Title
* Last modified
* Editor type
* Folder
* Favorite indicator

Maximum:

6 notes

Quick actions:

* Open
* Pin
* Favorite

---

# 6. Browser Activity

Displays:

* Recently visited pages
* Recent downloads
* Favorite bookmarks

Each item shows:

* Website title
* URL
* Visit time
* Favicon

Quick action:

"Continue Browsing"

---

# 7. Brain Games Widget

Displays:

* Last played game
* Highest score
* Total games played
* Daily streak

Primary button:

"Play Now"

---

# 8. QR Generator Widget

Displays:

* Recently generated QR codes
* Most used QR type

Quick buttons:

* Generate Text QR
* Generate URL QR
* Generate Wi-Fi QR

---

# 9. Productivity Statistics

Display as animated cards.

Metrics:

* Tasks Completed Today
* Tasks Completed This Week
* Notes Created
* Notes Edited
* Time Spent Writing
* Games Played
* QR Codes Generated

Statistics update in real time.

---

# 10. Storage Overview

Displays:

* Flutter local persistence usage
* Number of tasks
* Number of notes
* Bookmarks
* QR history
* Game data

Include a progress indicator.

---

# Widget System

Every dashboard section is a widget.

Widgets can be:

* Moved
* Hidden
* Resized
* Restored

Changes are saved automatically.

---

# Widget Sizes

Supported sizes:

* Small
* Medium
* Large
* Full Width

Widgets should snap to the dashboard grid.

---

# Widget Customization

Users may:

* Rearrange widgets
* Resize widgets
* Hide widgets
* Restore default layout

Changes persist in Flutter local persistence.

---

# Drag-and-Drop

Widgets support drag-and-drop.

Requirements:

* Smooth animation
* Drop indicator
* Auto-save layout
* Keyboard alternative for accessibility

---

# Search Integration

A search field at the top of the dashboard provides instant access to:

* Tasks
* Notes
* Browser history
* Bookmarks
* QR history
* Settings

Shortcut:

Ctrl + K

---

# Command Palette Shortcut

Display a shortcut hint for:

Ctrl + Shift + P

Selecting the hint opens the command palette.

---

# Notifications Panel

A notification icon opens a slide-over panel.

Shows:

* Due tasks
* Reminder alerts
* Application updates (future)
* Recent achievements

Notifications can be:

* Marked as read
* Dismissed
* Cleared

---

# Daily Productivity Score

Calculate a daily score based on:

* Completed tasks
* Notes created
* Writing activity
* Brain games
* Goals achieved

Display:

* Percentage
* Circular progress indicator
* Motivational message

---

# Recent Activity Timeline

Chronological feed showing:

* Task completed
* Note edited
* QR generated
* Game played
* Bookmark added

Each activity includes:

* Icon
* Description
* Timestamp

---

# Dashboard Settings

Users can configure:

* Visible widgets
* Widget order
* Default layout
* Greeting display
* Productivity quotes
* Calendar visibility

---

# Empty States

If no data exists:

Welcome Card remains visible.

Other widgets display helpful prompts.

Example:

"No tasks yet."

Button:

Create Task

---

# Performance Requirements

Dashboard load time:

< 500ms

Widget refresh:

Instant

Statistics update:

Real time

Drag-and-drop animation:

60 FPS

---

# Flutter local persistence Schema

```json
{
  "layout": [],
  "hiddenWidgets": [],
  "widgetSizes": {},
  "lastOpened": ""
}
```

---

# Keyboard Shortcuts

| Shortcut         | Action            |
| ---------------- | ----------------- |
| Ctrl + K         | Search            |
| Ctrl + Shift + P | Command Palette   |
| Ctrl + N         | New Note          |
| Ctrl + T         | New Task          |
| F5               | Refresh Dashboard |

---

# Acceptance Criteria

The Dashboard is complete when:

* All widgets load correctly
* Widgets are draggable and resizable
* Layout persists across launches
* Statistics update automatically
* Quick actions work without delay
* Search is accessible from the dashboard
* Keyboard shortcuts function correctly
* Empty states are informative
* Performance targets are met
* The dashboard provides a polished, customizable home screen for the entire application
