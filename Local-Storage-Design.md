# 03-Local-Storage-Design.md

# Flutter local persistence Architecture

## Overview

Productivity Hub is designed as a fully offline-first application.

All user data is stored locally on the user's device using Flutter local persistence APIs.

No external database, backend, cloud storage, or account system is required for Version 1.

---

# Storage Goals

The storage system must provide:

* Fast read/write operations
* Offline functionality
* Data persistence
* Data validation
* Import/export support
* Backup capability
* Future migration support
* Reliable recovery from corruption

---

# Storage Principles

## Principle 1

Every feature owns its own storage namespace.

Example:

```text
ph_tasks
ph_notes
ph_browser
ph_games
ph_qr
ph_settings
```

---

## Principle 2

Never store UI state together with business data.

Incorrect:

```json
{
  "taskTitle": "Finish Report",
  "sidebarOpen": true
}
```

Correct:

```json
{
  "taskTitle": "Finish Report"
}
```

Store UI preferences separately.

---

## Principle 3

Every stored object must contain:

```json
{
  "id": "",
  "createdAt": "",
  "updatedAt": ""
}
```

---

# Storage Namespaces

## Application Settings

Key:

```text
ph_settings
```

Contains:

```json
{
  "theme": "Ocean Blue",
  "themeMode": "dark",
  "accentColor": "#3B82F6",
  "fontScale": 1,
  "uiDensity": "standard",
  "glassLevel": 0.8,
  "animations": true,
  "sidebarCollapsed": false,
  "startupPage": "dashboard"
}
```

---

# Tasks Storage

Key:

```text
ph_tasks
```

Structure:

```json
{
  "tasks": []
}
```

---

# Task Model

```json
{
  "id": "uuid",
  "title": "Complete project",
  "description": "Finish PRD",
  "priority": "high",
  "status": "pending",
  "dueDate": "2026-07-03",
  "completed": false,
  "tags": ["work"],
  "createdAt": "",
  "updatedAt": ""
}
```

---

# Task Priorities

Allowed values:

```text
low
medium
high
urgent
```

---

# Task Status

Allowed values:

```text
pending
in-progress
completed
cancelled
```

---

# Notes Storage

Key:

```text
ph_notes
```

Structure:

```json
{
  "notes": []
}
```

---

# Note Model

```json
{
  "id": "uuid",
  "title": "Meeting Notes",
  "content": "",
  "editorType": "markdown",
  "folderId": "",
  "favorite": false,
  "pinned": false,
  "tags": [],
  "createdAt": "",
  "updatedAt": ""
}
```

---

# Supported Editor Types

```text
markdown
rich-text
```

---

# Folder Storage

Key:

```text
ph_note_folders
```

Model:

```json
{
  "id": "",
  "name": "Work",
  "createdAt": ""
}
```

---

# Browser Storage

Key:

```text
ph_browser
```

Structure:

```json
{
  "bookmarks": [],
  "history": [],
  "downloads": []
}
```

---

# Bookmark Model

```json
{
  "id": "",
  "title": "OpenAI",
  "url": "https://example.com",
  "favicon": "",
  "createdAt": ""
}
```

---

# Browser History Model

```json
{
  "id": "",
  "title": "",
  "url": "",
  "visitedAt": ""
}
```

---

# Download History Model

```json
{
  "id": "",
  "filename": "",
  "path": "",
  "size": 0,
  "downloadedAt": ""
}
```

---

# QR Storage

Key:

```text
ph_qr
```

Structure:

```json
{
  "history": []
}
```

---

# QR Model

```json
{
  "id": "",
  "type": "url",
  "value": "https://example.com",
  "image": "",
  "createdAt": ""
}
```

---

# Supported QR Types

```text
text
url
email
wifi
phone
contact
```

---

# Brain Games Storage

Key:

```text
ph_games
```

Structure:

```json
{
  "scores": [],
  "achievements": [],
  "statistics": {}
}
```

---

# Score Model

```json
{
  "id": "",
  "game": "memory-match",
  "score": 1250,
  "duration": 60,
  "playedAt": ""
}
```

---

# Achievement Model

```json
{
  "id": "",
  "title": "First Victory",
  "unlockedAt": ""
}
```

---

# Dashboard Storage

Key:

```text
ph_dashboard
```

Contains dashboard preferences.

```json
{
  "widgets": [],
  "layout": "default"
}
```

---

# Search Index Storage

Key:

```text
ph_search
```

Used for:

* Fast search
* Recent searches
* Search suggestions

---

# Notification Storage

Key:

```text
ph_notifications
```

Stores:

```json
{
  "dismissed": [],
  "preferences": {}
}
```

---

# Flutter local persistence Service Layer

Create centralized helper functions.

Example:

```typescript
getItem()
setItem()
removeItem()
clearNamespace()
backupData()
restoreData()
```

All storage access must go through these helpers.

---

# Validation Rules

Before saving:

Validate:

* Required fields
* Data types
* Enum values
* Date formats
* Array structures

Invalid objects must never be persisted.

---

# Data Migration System

Future application updates may change data structures.

Each storage namespace should contain:

```json
{
  "version": 1
}
```

Example:

```json
{
  "version": 1,
  "tasks": []
}
```

Allows migration later.

---

# Storage Versioning

Current Version:

```text
v1
```

Future:

```text
v2
v3
v4
```

Migration service should automatically update old schemas.

---

# Auto Save Strategy

Notes:

Every 5 seconds while editing.

Tasks:

Immediately after modification.

Settings:

Immediately after change.

QR History:

Immediately after generation.

Browser History:

Immediately after visit.

---

# Backup System

Users can create a full application backup.

Format:

```text
.json
```

Contains:

* Tasks
* Notes
* Browser Data
* QR History
* Game Scores
* Settings

---

# Backup Structure

```json
{
  "version": 1,
  "exportDate": "",
  "tasks": {},
  "notes": {},
  "browser": {},
  "games": {},
  "qr": {},
  "settings": {}
}
```

---

# Restore System

Users can import a backup file.

Process:

1. Validate file
2. Verify schema version
3. Create safety snapshot
4. Restore data
5. Restart application state

---

# Recovery Strategy

If corruption is detected:

1. Attempt repair
2. Use last valid snapshot
3. Notify user
4. Restore backup

Application must never crash because of corrupted Flutter local persistence.

---

# Storage Limits

Recommended limits:

Tasks:

10,000+

Notes:

5,000+

Bookmarks:

10,000+

QR Records:

5,000+

Game Scores:

50,000+

These limits are far beyond normal personal usage.

---

# Search Optimization

When loading:

Build lightweight search indexes for:

* Task titles
* Note titles
* Note content
* Bookmarks
* History
* QR records

This enables instant global search.

---

# Import / Export

Supported exports:

* JSON
* Markdown Notes
* TXT Notes

Future:

* PDF
* DOCX

---

# Security

Sensitive information should never be stored in plain text if future features introduce secrets.

Version 1 stores only personal productivity data.

No authentication information is stored.

---

# Flutter local persistence Checklist

The storage system must support:

* Offline-first usage
* Fast access
* Validation
* Versioning
* Backups
* Recovery
* Import/export
* Search indexing
* Automatic saving
* Future migrations

The entire application must remain functional without internet connectivity while preserving all user data safely on the local device.
