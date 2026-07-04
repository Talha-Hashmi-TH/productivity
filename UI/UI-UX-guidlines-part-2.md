# 01-UI-UX-Guidelines.md (Part 2)

# Forms & Interactive Components

## Design Principles

Forms should feel lightweight, responsive, and forgiving.

Requirements:

* Instant validation where appropriate
* Clear error messages
* Visible required fields
* Keyboard-first navigation
* Consistent spacing
* Smooth focus transitions

---

# Input Specifications

## Standard Text Input

Height: **42px**

Features:

* Rounded corners (14px)
* Leading/trailing icons (optional)
* Placeholder text
* Clear button
* Character counter (optional)

States:

* Default
* Hover
* Focused
* Filled
* Disabled
* Error
* Success

---

## Multiline Text Area

Features:

* Auto-resize
* Markdown support (where applicable)
* Spell check
* Line numbers (optional)
* Drag-and-drop text support

Minimum height:

120px

---

## Dropdown

Features:

* Searchable options
* Keyboard navigation
* Multi-select (optional)
* Checkmarks for selected items

---

## Toggle Switch

Used for:

* Notifications
* Dark mode
* Auto-save
* Compact mode
* Animations
* Experimental features

Animated transition:

200ms

---

## Checkbox

Used for:

* Task completion
* Settings
* Multi-selection
* Batch actions

Supports:

* Checked
* Unchecked
* Indeterminate

---

## Radio Button

Used for mutually exclusive selections such as:

* Theme mode
* Default note type
* Startup page

---

# Validation Rules

Validation should occur:

* While typing (where appropriate)
* On blur
* Before saving

Validation messages should be concise and actionable.

Example:

❌ "Title cannot be empty."

✅ "Enter a title to save this note."

---

# Dialogs

Dialogs should use a centered modal layout.

Specifications:

* Rounded corners (24px)
* Frosted glass background
* Dimmed backdrop
* Escape key closes dialog (unless destructive)
* Enter confirms primary action

Dialog sizes:

* Small: 360px
* Medium: 520px
* Large: 720px
* Fullscreen (editor mode)

---

# Confirmation Dialogs

Used for:

* Delete note
* Delete task
* Reset settings
* Clear browser history
* Remove bookmarks

Must clearly state:

* What will happen
* Whether the action is reversible

---

# Context Menus

Right-click menus should support:

* Icons
* Keyboard shortcuts
* Nested menus
* Disabled items
* Hover highlights

Examples:

Notes:

* Rename
* Duplicate
* Pin
* Export
* Delete

Tasks:

* Complete
* Edit
* Duplicate
* Delete

Browser:

* Reload
* Bookmark
* Copy URL
* Open in New Tab

---

# Toast Notifications

Position:

Bottom-right

Duration:

3–5 seconds

Types:

* Success
* Error
* Warning
* Information

Examples:

✓ Task created

✓ Note saved

✓ QR copied

⚠ Browser offline

✕ Export failed

---

# Loading Indicators

Avoid blocking the interface whenever possible.

Types:

* Skeleton loaders
* Circular spinner
* Progress bar
* Shimmer placeholders

Use skeleton screens for:

* Dashboard
* Notes list
* Browser history
* Task list

---

# Progress Indicators

Linear:

* File export
* Backup
* Large operations

Circular:

* QR generation
* Game loading
* Note import

---

# Empty States

Every empty page should contain:

* Friendly illustration
* Short explanation
* Primary action button

Examples:

## No Tasks

"You're all caught up."

Button:

* Create Task

---

## No Notes

"Start writing your first note."

Button:

New Note

---

## No Bookmarks

"Bookmark your favorite websites."

Button:

Open Browser

---

## No QR History

"Generated QR codes will appear here."

Button:

Generate QR

---

# Command Palette

Shortcut:

Ctrl + Shift + P

Design:

Centered overlay

Rounded corners

Blur background

Search field at top

Keyboard navigation

Recent commands

Pinned commands

Categories:

* Navigation
* Notes
* Tasks
* Browser
* QR
* Games
* Settings

---

# Keyboard Navigation

The application must be fully usable without a mouse.

Examples:

Tab

Move between controls

Shift + Tab

Move backward

Arrow keys

Navigate lists

Enter

Open item

Space

Toggle checkbox

Esc

Close dialogs

Ctrl + K

Global search

Ctrl + Shift + P

Command palette

---

# Drag and Drop

Supported for:

* Notes
* Task ordering
* Browser tabs
* Images in notes
* File import

Animations should provide clear visual feedback.

---

# Tooltips

Appear after:

500ms hover delay

Should include:

* Action description
* Keyboard shortcut (if available)

Example:

Save Note

Ctrl + S

---

# Animations

All animations should feel subtle and purposeful.

Target duration:

150–300ms

Animation types:

* Fade
* Slide
* Scale
* Blur
* Opacity
* Elevation

Avoid:

* Bouncing
* Excessive rotation
* Flashing effects

---

# Page Transitions

When switching modules:

* Fade out current page
* Slide in next page
* Preserve scroll position where appropriate

Duration:

220ms

---

# Micro-interactions

Buttons:

* Slight scale on press
* Shadow adjustment
* Ripple/light effect

Cards:

* Lift slightly on hover

Sidebar:

* Smooth active indicator movement

Checkboxes:

* Animated checkmark

Progress bars:

* Smooth fill animation

---

# Accessibility

Support:

* Screen readers
* Keyboard-only navigation
* High contrast mode
* Reduced motion
* Adjustable font scaling

Interactive elements must meet recommended touch and click target sizes (minimum 40×40px).

---

# Responsive Desktop Behavior

Although optimized for desktop, the app should adapt to various window sizes.

Breakpoints:

* Small: 1024px+
* Medium: 1280px+
* Large: 1440px+
* Ultra-wide: 1920px+

Sidebar behavior:

* Expanded by default
* Collapsible
* Remembers last state via Flutter local persistence

---

# Error States

Every module should gracefully handle errors.

Display:

* Clear message
* Suggested action
* Retry button (where applicable)

Never show raw stack traces or technical errors to the end user.

---

# Reusable Component Library

Core reusable components include:

* PrimaryButton
* SecondaryButton
* IconButton
* SearchBar
* Sidebar
* TopToolbar
* StatusBar
* Card
* Modal
* Toast
* Dropdown
* Tabs
* Accordion
* Tooltip
* ProgressBar
* SkeletonLoader
* EmptyState
* ConfirmationDialog
* ContextMenu
* ThemeSwitcher
* ColorPicker
* CommandPalette

All components should be theme-aware and reusable across the application.
