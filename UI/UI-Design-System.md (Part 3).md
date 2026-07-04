# 12-UI-Design-System.md (Part 3)

# Component Library

## Overview

All UI components must be:

* Reusable
* Theme-aware
* Accessible
* Keyboard navigable
* Responsive
* Animation-ready
* Independent of business logic

Each component should expose:

* Variants
* Sizes
* States
* Icons
* Accessibility labels
* Theme support

---

# Buttons

Buttons are the primary interaction element.

## Variants

* Primary
* Secondary
* Tertiary
* Ghost
* Outline
* Destructive
* Success
* Warning
* Link
* Icon Only

---

## Sizes

| Size   | Height | Padding |
| ------ | ------ | ------- |
| XS     | 28px   | 8px     |
| Small  | 36px   | 12px    |
| Medium | 44px   | 16px    |
| Large  | 52px   | 20px    |
| XL     | 60px   | 24px    |

Default:

Medium

---

## Button States

Every button supports:

* Default
* Hover
* Focus
* Pressed
* Loading
* Disabled

---

## Loading Button

Displays:

* Spinner
* Disabled interaction
* Maintains width
* Preserves icon alignment

---

## Floating Action Button

Diameter:

64px

Features:

* Glass background
* Floating shadow
* Expand animation
* Optional badge

---

# Icon Button

Sizes:

* 32px
* 40px
* 48px
* 56px

Used for:

* Toolbar
* Navigation
* Browser controls
* Window controls

---

# Input Fields

Variants:

* Filled
* Outlined
* Glass

Features:

* Floating label
* Placeholder
* Helper text
* Error message
* Success indicator
* Prefix icon
* Suffix icon

---

# Search Box

Integrated features:

* Search icon
* Clear button
* Voice search placeholder (future)
* Keyboard shortcut hint

Supports instant filtering.

---

# Password Field

Additional controls:

* Show password
* Hide password
* Strength indicator
* Caps Lock warning

---

# Text Area

Features:

* Auto-resize
* Character counter
* Markdown support (optional)
* Resize handle
* Spell checking

---

# Rich Text Toolbar

Includes:

* Bold
* Italic
* Underline
* Strike
* Font
* Font Size
* Lists
* Alignment
* Colors
* Tables
* Images
* Links

Toolbar adapts to available width.

---

# Checkbox

States:

* Checked
* Unchecked
* Indeterminate
* Disabled

Supports keyboard toggling.

---

# Radio Button

Features:

* Animated selection
* Group validation
* Disabled state

---

# Toggle Switch

Animation duration:

200ms

Displays:

* On
* Off

Supports labels.

---

# Slider

Supports:

* Single value
* Range selection

Display:

* Tick marks
* Labels
* Tooltip

---

# Progress Bar

Variants:

* Linear
* Circular
* Segmented

Used for:

* Downloads
* Tasks
* Goals
* Loading

---

# Badge

Variants:

* Primary
* Secondary
* Success
* Warning
* Error
* Neutral

Shapes:

* Rounded
* Pill

---

# Chip

Types:

* Action
* Filter
* Input
* Suggestion

Supports removable chips.

---

# Avatar

Sizes:

* XS
* Small
* Medium
* Large
* XL

Fallback:

User initials

---

# Cards

Every module uses cards.

Card variants:

* Glass
* Elevated
* Flat
* Interactive

---

# Card Sections

Supported:

* Header
* Body
* Footer
* Actions

Cards may contain nested widgets.

---

# Dashboard Widget Card

Includes:

* Title
* Icon
* Actions
* Content
* Footer

Supports drag-and-drop.

---

# Modal Dialog

Sizes:

* Small
* Medium
* Large
* Fullscreen

Features:

* Glass effect
* Escape to close
* Focus trap
* Animated appearance

---

# Confirmation Dialog

Contains:

* Icon
* Title
* Description
* Confirm
* Cancel

Destructive actions use warning colors.

---

# Drawer

Positions:

* Left
* Right
* Bottom

Animation:

Slide + Fade

---

# Popover

Supports:

* Rich content
* Forms
* Actions
* Keyboard navigation

---

# Tooltip

Delay:

300ms

Positions:

* Top
* Bottom
* Left
* Right

Should never obstruct primary content.

---

# Toast Notification

Positions:

* Top Right
* Bottom Right

Types:

* Success
* Error
* Warning
* Information

Auto-dismiss after configurable duration.

---

# Navigation Sidebar

Features:

* Icons
* Labels
* Active indicator
* Collapse
* Expand
* Nested menus

Collapsed width:

80px

Expanded width:

280px

---

# Top Toolbar

Contains:

* Global Search
* Quick Actions
* Notifications
* Theme Switcher
* User Menu

Height:

64px

---

# Tabs

Variants:

* Standard
* Underline
* Pill

Supports:

* Keyboard navigation
* Drag reorder
* Close buttons (Browser)

---

# Accordion

Features:

* Smooth animation
* Nested accordions
* Expand All
* Collapse All

---

# Tree View

Used for:

* Notes folders
* File navigation
* Settings hierarchy

Supports:

* Expand
* Collapse
* Drag-and-drop
* Keyboard navigation

---

# Data Table

Features:

* Sorting
* Filtering
* Pagination
* Sticky headers
* Resizable columns
* Selection

---

# Context Menu

Supports:

* Icons
* Nested menus
* Shortcuts
* Separators

Opens using:

Right-click

---

# Command Palette

Shortcut:

Ctrl + Shift + P

Features:

* Fuzzy search
* Commands
* Navigation
* Recent actions
* Keyboard-only workflow

---

# Empty States

Every empty state includes:

* Illustration
* Title
* Description
* Primary Action
* Optional Secondary Action

Examples:

* No Tasks
* No Notes
* No Bookmarks
* No Downloads
* No QR Codes

---

# Skeleton Loader

Variants:

* Card
* List
* Table
* Text
* Avatar

Animation:

Shimmer effect

---

# Charts

Supported types:

* Line
* Bar
* Pie
* Donut
* Area
* Radial Progress

Charts adapt automatically to the active theme.

---

# Calendar Component

Features:

* Month View
* Week View
* Day View (future)
* Event indicators
* Keyboard navigation

---

# Notification Panel

Displays:

* Recent notifications
* Mark all as read
* Filter categories
* Clear history

---

# Status Indicators

Use standardized colors:

* Green = Success
* Blue = Information
* Orange = Warning
* Red = Error
* Gray = Neutral

Icons should accompany color where appropriate.

---

# Accessibility Requirements

Every component must support:

* Tab navigation
* Screen readers
* Focus indicators
* Keyboard shortcuts
* High contrast themes
* Minimum touch target of 44×44px where applicable

---

# Component Naming Convention

Use a consistent naming structure:

```text id="component-naming"
UiButton
UiCard
UiDialog
UiInput
UiToast
UiSidebar
UiTabs
UiTable
UiBadge
UiAvatar
UiCommandPalette
```

Component props should be predictable and shared across the design system where possible.

---

# Acceptance Criteria

The component library is complete when:

* All core components are reusable and theme-aware.
* Components expose standardized variants, sizes, and states.
* Keyboard navigation and accessibility are built into every component.
* Visual consistency is maintained across all modules.
* Components are optimized for Electron desktop performance and support the application's glassmorphism design language.
