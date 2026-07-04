# 07-Notes-Editor.md (Part 2)

# Note Templates

## Overview

Templates enable users to quickly create structured notes without repeatedly formatting documents.

Templates are stored locally and can be customized.

---

# Default Templates

The application includes professionally designed templates.

## Blank Note

An empty document.

---

## Meeting Notes

Sections:

* Date
* Participants
* Agenda
* Discussion
* Decisions
* Action Items

---

## Daily Journal

Sections:

* Date
* Mood
* Highlights
* Challenges
* Gratitude
* Tomorrow's Goals

---

## Study Notes

Sections:

* Subject
* Topic
* Key Concepts
* Important Definitions
* Examples
* Summary
* Revision Questions

---

## Project Notes

Sections:

* Project Name
* Objectives
* Requirements
* Milestones
* Risks
* Resources
* Timeline

---

## Recipe

Sections:

* Ingredients
* Instructions
* Notes
* Preparation Time
* Cooking Time

---

# Custom Templates

Users may:

* Create
* Edit
* Rename
* Delete
* Duplicate

Templates are stored separately from notes.

---

# Split View

Markdown editor supports:

* Editor only
* Preview only
* Split View

Split View displays:

```text id="n7fj1r"
┌──────────────────────┬──────────────────────┐
│ Markdown             │ Live Preview         │
│                      │                      │
│                      │                      │
└──────────────────────┴──────────────────────┘
```

Changes update the preview instantly.

---

# Rich Text Features

Additional capabilities:

* Drag-and-drop images
* Resize images
* Table editing
* Hyperlink editing
* Text highlighting
* Nested lists
* Block quotes
* Horizontal dividers
* Undo/Redo history

---

# Image Support

Users may:

* Insert images
* Paste screenshots
* Drag images into the editor
* Resize images
* Align images
* Add captions

Supported formats:

* PNG
* JPG
* JPEG
* SVG
* WEBP

---

# Tables

Table features:

* Insert table
* Add row
* Remove row
* Add column
* Remove column
* Merge cells (future)
* Cell alignment
* Header row
* Alternate row shading

---

# Code Blocks

Supported in both editors.

Features:

* Syntax highlighting
* Copy button
* Line numbers (optional)
* Monospaced font
* Horizontal scrolling

---

# Checklists

Interactive checklists support:

* Completion toggle
* Nested checklist items
* Progress calculation

Markdown checklists should remain compatible with standard Markdown syntax.

---

# Attachments

Users may attach files to notes.

Supported:

* PDF
* DOCX
* TXT
* ZIP
* Images

Attachments remain local.

---

# Version History

Each note maintains an edit history.

Capabilities:

* View previous versions
* Restore previous version
* Compare versions (future)

Version history should be stored efficiently.

---

# Reading Mode

Reading Mode removes editing controls.

Features:

* Clean typography
* Distraction-free layout
* Adjustable zoom
* Fullscreen support

---

# Fullscreen Mode

Hide:

* Sidebar
* Toolbar
* Status Bar

Display only the document.

Shortcut:

F11

---

# Word Statistics

Display:

* Words
* Characters
* Characters (excluding spaces)
* Paragraphs
* Lines
* Reading time
* Estimated speaking time

Statistics update in real time.

---

# Find & Replace

Shortcut:

Ctrl + H

Features:

* Find
* Replace
* Replace All
* Match Case
* Whole Word
* Regular Expression (future)

---

# Export

Supported formats:

* Markdown (.md)
* HTML
* PDF
* Plain Text (.txt)
* DOCX (future)

Export options:

* Current Note
* Selected Notes
* Entire Folder

---

# Import

Supported formats:

* Markdown
* TXT
* HTML

Future support:

* DOCX
* PDF Import
* OneNote Import

---

# Printing

Users can print notes.

Options:

* Page Size
* Margins
* Orientation
* Headers
* Footers

Print Preview required.

---

# Keyboard Shortcuts

| Shortcut         | Action         |
| ---------------- | -------------- |
| Ctrl + N         | New Note       |
| Ctrl + S         | Save (Manual)  |
| Ctrl + F         | Find           |
| Ctrl + H         | Find & Replace |
| Ctrl + P         | Print          |
| Ctrl + B         | Bold           |
| Ctrl + I         | Italic         |
| Ctrl + U         | Underline      |
| Ctrl + Z         | Undo           |
| Ctrl + Shift + Z | Redo           |
| F11              | Fullscreen     |

---

# Flutter local persistence Schema

Storage Key:

```text id="x0kq7w"
ph_notes
```

Structure:

```json id="bmxz58"
{
  "version": 1,
  "notes": [],
  "folders": [],
  "templates": []
}
```

---

# Error Handling

The Notes module must recover gracefully from:

* Corrupted note data
* Missing folders
* Invalid formatting
* Failed imports
* Export failures
* Missing attachments

Users should never lose saved content.

---

# Performance Targets

* Open note under 100ms
* Auto-save under 50ms
* Search under 50ms
* Render large documents smoothly
* Switch between notes instantly

---

# Acceptance Criteria

The Notes module is complete when:

* Users can create, edit, organize, and delete notes.
* Both Markdown and Rich Text editors are fully functional.
* Templates accelerate note creation.
* Split View and Reading Mode work correctly.
* Images, tables, checklists, and code blocks are supported.
* Auto-save prevents data loss.
* Search, import, export, and printing operate reliably.
* Version history records edits.
* Flutter local persistence persists all note data.
* Keyboard shortcuts improve productivity.
* Accessibility and performance requirements are satisfied.
