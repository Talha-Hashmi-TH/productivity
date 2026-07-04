# 01-UI-UX-Guidelines.md (Part 1)

# UI/UX Design System

## Overview

ProductivityHub should feel like a premium desktop application rather than a mobile layout stretched onto desktop.

The interface should combine the elegance of macOS applications with the familiarity of modern productivity software such as Notion, Microsoft Loop, Craft, Arc Browser, and Things 3, while remaining unique.

The design must prioritize:

* Simplicity
* Consistency
* Speed
* Readability
* Accessibility
* Delightful micro-interactions

---

# Design Principles

## 1. Minimal Interface

Only display controls that are necessary for the current task.

Avoid visual clutter.

Keep generous whitespace.

---

## 2. Content First

Content should always receive the highest visual priority.

Examples:

* Notes occupy most of the screen.
* Browser focuses on webpages.
* Tasks emphasize task lists.
* Dashboard highlights today's information.

---

## 3. Progressive Disclosure

Hide advanced settings until needed.

Examples:

* Advanced editor tools inside expandable toolbar.
* Browser developer tools hidden.
* Advanced QR options collapsed.
* Optional settings grouped separately.

---

## 4. Consistency

Every screen should use identical:

* Border radius
* Typography
* Animations
* Button styles
* Card styles
* Input fields
* Icon sizes
* Navigation patterns

---

# Window Layout

```
┌───────────────────────────────────────────────────────┐
│ Custom Title Bar                                      │
├────────────┬──────────────────────────────────────────┤
│ Sidebar    │ Top Toolbar                              │
│            ├──────────────────────────────────────────┤
│            │                                          │
│            │                                          │
│            │           Main Content                   │
│            │                                          │
│            │                                          │
│            ├──────────────────────────────────────────┤
│            │ Status Bar                               │
└────────────┴──────────────────────────────────────────┘
```

---

# Window Components

## Custom Title Bar

Contains:

* App Logo
* Current Page
* Global Search
* Window Controls
* User Preferences
* Theme Button

Height:

48px

Blur enabled.

---

## Sidebar

Width:

Expanded: 260px

Collapsed: 78px

Contains:

* Logo
* Navigation
* Favorites
* Settings Shortcut

Should support collapse animation.

---

## Main Toolbar

Height:

64px

Contains contextual actions.

Example:

Notes:

* New
* Save
* Export
* Search
* Formatting

Tasks:

* Add Task
* Filter
* Sort
* Calendar

Browser:

* Address Bar
* Navigation
* Refresh
* Tabs

---

## Status Bar

Displays:

* Storage usage
* Sync status (future)
* Keyboard shortcuts
* Version
* Current theme

Height:

30px

---

# Grid System

Desktop only.

12-column responsive grid.

Margins:

24px

Content max width:

1600px

Cards use:

8px spacing multiples.

---

# Spacing System

Use an 8-point design system.

| Token | Value |
| ----- | ----: |
| XS    |   4px |
| SM    |   8px |
| MD    |  16px |
| LG    |  24px |
| XL    |  32px |
| XXL   |  48px |
| XXXL  |  64px |

Never use arbitrary spacing values.

---

# Border Radius

| Component | Radius |
| --------- | ------ |
| Buttons   | 12px   |
| Cards     | 20px   |
| Dialogs   | 24px   |
| Sidebar   | 28px   |
| Inputs    | 14px   |
| Images    | 16px   |
| Windows   | 24px   |

Rounded corners should create a soft and premium appearance.

---

# Elevation System

Level 1

Small cards.

Level 2

Floating toolbars.

Level 3

Dialogs.

Level 4

Command palette.

Level 5

Context menus.

Each level increases blur and shadow subtly without becoming visually heavy.

---

# Glassmorphism

Every floating element should include:

* Background opacity between 65–85%
* Blur effect
* Soft border
* Gentle shadow
* Rounded corners

Avoid excessive transparency that reduces readability.

---

# Blur Guidelines

Sidebar:

Medium blur.

Dialogs:

Heavy blur.

Toolbar:

Light blur.

Cards:

Very subtle blur.

Dropdowns:

Medium blur.

---

# Color Usage

The UI should use three color layers:

Primary Color

Used for:

* Buttons
* Active tabs
* Progress bars
* Links
* Highlights

Secondary Color

Used for:

* Cards
* Panels
* Hover states

Neutral Colors

Used for:

* Backgrounds
* Borders
* Typography
* Dividers

---

# Typography

Font Family

Primary:

SF Pro Display (or Inter as fallback)

Monospace:

JetBrains Mono

Markdown Code Blocks:

JetBrains Mono

---

# Font Scale

| Usage   | Size |
| ------- | ---- |
| Hero    | 40px |
| H1      | 34px |
| H2      | 28px |
| H3      | 24px |
| H4      | 20px |
| H5      | 18px |
| Body    | 16px |
| Small   | 14px |
| Caption | 12px |

---

# Font Weight

Regular

400

Medium

500

Semi Bold

600

Bold

700

Extra Bold

800

---

# Icons

Library:

Lucide Flutter

Sizes:

Small:

16px

Normal:

20px

Toolbar:

22px

Sidebar:

24px

Large:

32px

Icons should have consistent stroke width.

---

# Buttons

Types:

Primary

Secondary

Ghost

Outline

Danger

Success

Icon Button

Split Button

Loading Button

---

## Primary Button

Filled.

Rounded.

Soft shadow.

Animated hover.

Height:

42px

---

## Secondary Button

Outlined.

Transparent background.

Hover fill.

---

## Ghost Button

No border.

Used inside toolbars.

---

## Danger Button

Red accent.

Confirmation required for destructive actions.

---

# Inputs

Rounded corners.

Clear placeholder.

Animated focus.

Focus ring.

Optional leading icon.

Optional trailing action.

---

Supported Inputs

* Text
* Password
* Email
* Search
* Number
* Date
* Time
* URL
* Multiline
* Rich Text
* Markdown

---

# Search Bar

Persistent global search in the title bar.

Features:

* Instant filtering
* Recent searches
* Keyboard navigation
* Search suggestions
* Highlight matching text

Shortcut:

Ctrl + K

---

# Cards

Cards are the primary surface throughout the application.

Every card includes:

* Rounded corners
* Soft shadow
* Subtle hover elevation
* Glass background
* Smooth transitions

---

# Card Layout

Header

Content

Footer (optional)

Actions (optional)

Status Badge (optional)

---

# Navigation

Sidebar items include:

* Icon
* Label
* Active indicator
* Hover animation
* Notification badge (optional)

The active page should be highlighted with the current accent color and a subtle background.

---

# Scrollbars

Use custom thin scrollbars.

Requirements:

* Rounded thumb
* Auto-hide when inactive
* Smooth scrolling
* Match active theme color

---

# Dividers

Use subtle separators with low-contrast colors.

Avoid heavy borders.

Use spacing to separate sections whenever possible instead of visible lines.

---

# Focus States

Every interactive element must have a visible keyboard focus indicator.

Requirements:

* High contrast
* Rounded outline
* Theme-aware color
* Visible on all backgrounds

---

# Hover States

Interactive components should animate within 150–200ms.

Hover effects may include:

* Slight elevation
* Background tint
* Shadow increase
* Icon scale (maximum 5%)
* Cursor change

Avoid excessive movement or distracting animations.
