# 07-Notes-Editor.md (Part 1)

# Notes Editor Module

## Overview

The Notes module is one of the core features of Productivity Hub. It is designed to provide a professional writing environment for everything from quick notes and documentation to study material, journals, meeting notes, and project planning.

Unlike basic note applications, Productivity Hub provides two editing modes:

* Markdown Editor
* Rich Text Editor (Microsoft Word-like)

Users may freely choose which editor to use when creating a note.

All notes are stored locally and work completely offline.

---

# Objectives

Users should be able to:

* Create unlimited notes
* Organize notes into folders
* Write using Markdown or Rich Text
* Search instantly
* Pin important notes
* Mark favorites
* Auto-save changes
* Export notes
* Import notes
* View recently edited notes

---

# Module Layout

```text
┌─────────────────────────────────────────────────────────────┐
│ Toolbar                                                    │
├──────────────┬──────────────────────────────────────────────┤
│ Folder Tree  │ Editor                                      │
│              │                                              │
│              │                                              │
│              │                                              │
├──────────────┴──────────────────────────────────────────────┤
│ Status Bar                                                 │
└─────────────────────────────────────────────────────────────┘
```

---

# Main Components

The Notes module contains:

* Folder Sidebar
* Search
* Notes List
* Editor
* Formatting Toolbar
* Status Bar
* Properties Panel
* Preview Mode

---

# Folder Sidebar

Users can create unlimited folders.

Example:

```text
Notes
│
├── Personal
├── Work
├── Study
├── Journal
├── Recipes
├── Projects
└── Archive
```

Folders support:

* Rename
* Delete
* Reorder
* Nested folders
* Collapse/Expand

---

# Notes List

Each note displays:

* Title
* Folder
* Last Modified
* Editor Type
* Favorite
* Pinned
* Tags

Hover actions:

* Open
* Duplicate
* Move
* Delete
* Export

---

# Note Creation

Clicking **New Note** opens a creation dialog.

Fields:

* Title (Required)
* Folder
* Editor Type
* Tags
* Favorite
* Pin
* Template (Optional)

Buttons:

* Create
* Cancel

---

# Note Model

```json
{
  "id": "",
  "title": "",
  "content": "",
  "editorType": "markdown",
  "folderId": "",
  "favorite": false,
  "pinned": false,
  "tags": [],
  "template": "",
  "createdAt": "",
  "updatedAt": ""
}
```

---

# Supported Editor Types

* Markdown
* Rich Text

Users can define a default editor in Settings.

---

# Markdown Editor

Designed for users who prefer lightweight writing.

Features:

* Live preview
* Syntax highlighting
* Line numbers (optional)
* Word wrap
* Code blocks
* Tables
* Lists
* Checklists
* Images
* Links
* Quotes
* Footnotes
* Horizontal rules

---

# Markdown Toolbar

Toolbar actions:

* Bold
* Italic
* Heading
* List
* Checklist
* Numbered List
* Link
* Image
* Code
* Quote
* Table
* Divider

Keyboard shortcuts should insert Markdown syntax automatically.

---

# Rich Text Editor

A modern document editor similar to Microsoft Word.

Supported formatting:

* Bold
* Italic
* Underline
* Strikethrough
* Font Size
* Font Family
* Text Color
* Highlight Color
* Alignment
* Bulleted Lists
* Numbered Lists
* Tables
* Hyperlinks
* Images
* Horizontal Rules
* Code Blocks
* Quotes

The editor should support both toolbar actions and keyboard shortcuts.

---

# Formatting Toolbar

The toolbar adapts based on the active editor.

Common tools:

* Undo
* Redo
* Save
* Search
* Export
* Print
* Zoom
* Word Count

Rich Text-specific tools:

* Font Family
* Font Size
* Alignment
* Color Picker
* Highlight
* Table Tools

Markdown-specific tools:

* Preview Toggle
* Syntax Guide
* Markdown Shortcuts

---

# Editor Status Bar

Displays:

* Word Count
* Character Count
* Line Count
* Reading Time
* Cursor Position
* Auto-save Status
* Editor Type
* Zoom Level

Updates in real time.

---

# Auto Save

Notes automatically save:

* Every 5 seconds while typing
* When focus leaves the editor
* Before closing the application
* Before switching modules

Users should never lose recent changes.

---

# Search

Search supports:

* Note title
* Content
* Tags
* Folder name

Results update instantly as the user types.

---

# Favorites

Favorite notes appear:

* At the top of the Notes list (optional)
* In Dashboard widgets
* In Global Search

Users can toggle favorite status with a single click.

---

# Pinning

Pinned notes always appear before non-pinned notes within the current sorting order.

Multiple notes may be pinned.

---

# Empty State

If no notes exist:

Illustration

Message:

"Your ideas deserve a place to grow."

Primary Button:

Create Your First Note

---

# Accessibility

The Notes module must support:

* Keyboard-only editing
* Screen readers
* High contrast themes
* Reduced motion
* Adjustable font sizes
* Visible focus indicators

All formatting actions must be accessible without using a mouse.

---

# Performance Requirements

* Open note: <100ms
* Auto-save: <50ms
* Search: <50ms
* Render documents up to several thousand lines smoothly
* Editor interactions should remain responsive at 60 FPS where applicable
