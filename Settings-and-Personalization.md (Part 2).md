# 11-Settings-and-Personalization.md (Part 2)

# Notifications

## Overview

Users should have complete control over when and how Productivity Hub displays desktop notifications.

All notification preferences are stored locally.

---

# Notification Categories

Users can enable or disable notifications individually.

Supported categories:

* Task Reminders
* Overdue Tasks
* Daily Summary
* Weekly Summary
* Notes Auto-save Alerts (Optional)
* Brain Game Reminders
* QR Generation Completed
* Backup Completed
* Application Updates (Future)

---

# Notification Options

For each category:

* Enabled / Disabled
* Sound
* Banner Duration
* Priority
* Snooze Options

---

# Startup Behavior

Users may configure:

* Open at Dashboard
* Restore Last Opened Module
* Open Task Manager
* Open Notes
* Open Browser

Additional options:

* Launch Maximized
* Remember Window Size
* Remember Window Position
* Reopen Previous Session

---

# Data Management

## Backup

Users may create a complete application backup.

Supported format:

* JSON

Backup includes:

* Tasks
* Notes
* Browser Data
* QR History
* Game Data
* Settings
* Dashboard Layout

---

# Restore

Restore workflow:

1. Select Backup File
2. Validate Structure
3. Preview Contents
4. Confirm Restore
5. Replace Existing Data
6. Restart Application State

Always create a safety backup before restoring.

---

# Import

Supported imports:

* Tasks (JSON, CSV)
* Notes (Markdown, TXT, HTML)
* QR Batch (CSV, JSON)
* Browser Bookmarks (HTML - Future)

---

# Export

Users may export:

* Entire Application
* Tasks Only
* Notes Only
* Browser Data
* QR History
* Brain Game Statistics
* Settings

Formats:

* JSON
* CSV (where applicable)
* Markdown (Notes)
* HTML (Notes)

---

# Storage Management

Display:

* Total Flutter local persistence Usage
* Tasks Size
* Notes Size
* Browser Data Size
* QR Data Size
* Brain Games Size
* Settings Size

Actions:

* Clear Cache
* Optimize Storage
* Remove Temporary Files
* Reset Search Index

---

# Privacy

Options:

* Clear Browsing History
* Clear Download History
* Clear QR History
* Delete Brain Game Statistics
* Delete All Notes
* Delete All Tasks
* Delete All Application Data

Destructive actions require confirmation.

---

# Reset Options

Provide granular reset actions:

* Reset Appearance
* Reset Dashboard Layout
* Reset Browser Settings
* Reset Keyboard Shortcuts
* Reset Notifications
* Reset All Settings

A full factory reset removes all stored application data after explicit confirmation.

---

# Keyboard Shortcuts

Version 1 includes a shortcut viewer.

Display:

* Shortcut
* Description
* Module

Future versions may allow user-defined shortcut customization.

---

# About

Display:

* Application Name
* Version
* Build Number
* Flutter desktop Version
* Flutter Version
* Flutter SDK Version
* License Information

Buttons:

* View Changelog
* Open Documentation (Future)
* Check for Updates (Future)

---

# Flutter local persistence Schema

Storage Key:

```text id="settings-storage"
ph_settings
```

Structure:

```json id="settings-storage-json"
{
  "version": 1,
  "appearance": {
    "theme": "Ocean Blue",
    "mode": "system",
    "accentColor": "#60A5FA",
    "glassOpacity": 0.8,
    "blurStrength": 24
  },
  "startup": {
    "startupPage": "dashboard",
    "restoreSession": true,
    "rememberWindowState": true
  },
  "notifications": {
    "taskReminders": true,
    "dailySummary": true,
    "brainGames": true
  },
  "accessibility": {
    "highContrast": false,
    "reducedMotion": false,
    "largeText": false
  }
}
```

---

# Error Handling

Recover gracefully from:

* Corrupted settings
* Invalid theme values
* Missing storage keys
* Failed imports
* Failed restores

If settings become unreadable, restore defaults while preserving user data whenever possible.

---

# Performance Targets

* Apply settings instantly where possible.
* Theme changes under 100ms.
* Backup creation under 3 seconds for typical datasets.
* Restore progress displayed for larger backups.
* Storage statistics update without blocking the UI.

---

# Accessibility

The Settings module must support:

* Full keyboard navigation
* Screen reader compatibility
* High contrast mode
* Scalable text
* Clear focus indicators

Every setting must include an accessible label and descriptive help text where appropriate.

---

# Acceptance Criteria

The Settings & Personalization module is complete when:

* All appearance settings apply immediately.
* Twenty built-in themes are available with live preview.
* Custom accent colors work correctly.
* Startup, notification, and module preferences persist across launches.
* Backup and restore workflows operate reliably.
* Import and export functions support the defined formats.
* Storage management accurately reports local data usage.
* Privacy and reset options require confirmation and work safely.
* Accessibility requirements are met.
* All settings are persisted using Flutter local persistence and remain compatible with future schema migrations.
