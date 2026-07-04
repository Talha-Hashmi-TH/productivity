# 12-UI-Design-System.md (Part 1)

# UI Design System

# Overview

The Productivity Hub Design System defines every visual and interaction guideline used throughout the application.

The objective is to create a premium desktop experience inspired by:

* Apple iOS 26
* macOS
* Windows 11
* Modern SaaS applications
* Glassmorphism
* Fluent Motion
* Material Design 3

The interface should feel elegant, lightweight, responsive, and highly polished while maintaining excellent usability.

---

# Design Principles

The entire application follows these principles.

## 1. Simplicity

Every screen should prioritize the primary task.

Avoid visual clutter.

Every element must have a purpose.

---

## 2. Consistency

Components behave identically throughout the application.

Buttons, cards, dialogs, spacing, and animations should never vary unexpectedly.

---

## 3. Clarity

Visual hierarchy should immediately communicate:

* Primary actions
* Secondary actions
* Content importance
* Status

---

## 4. Delight

Small animations and micro-interactions make the application feel alive without distracting the user.

---

## 5. Accessibility

Every interface element must be:

* Keyboard accessible
* Screen reader compatible
* High contrast compatible
* Clearly labeled

---

# Visual Language

The visual style combines:

* Frosted Glass
* Soft Shadows
* Rounded Corners
* Smooth Motion
* Premium Typography
* Vibrant Accent Colors

Avoid harsh borders.

Prefer elevation and transparency.

---

# Layout System

The application uses a 12-column responsive desktop grid.

```text id="grid-layout"
┌────────────────────────────────────────────────────────────┐
│ 1 2 3 4 5 6 7 8 9 10 11 12                                 │
└────────────────────────────────────────────────────────────┘
```

Main content should align consistently across modules.

---

# Window Layout

```text id="window-layout"
┌──────────────────────────────────────────────────────────────┐
│ Custom Title Bar                                             │
├──────────────────────────────────────────────────────────────┤
│ Sidebar │ Toolbar                                            │
│         ├────────────────────────────────────────────────────┤
│         │                                                    │
│         │ Main Content                                       │
│         │                                                    │
│         │                                                    │
├─────────┴────────────────────────────────────────────────────┤
│ Status Bar                                                   │
└──────────────────────────────────────────────────────────────┘
```

---

# Content Width

Recommended maximum width:

```text id="content-width"
1600px
```

Minimum supported width:

```text id="min-width"
1200px
```

---

# Spacing System

Use an 8-point spacing system.

| Token | Value |
| ----- | ----: |
| xs    |   4px |
| sm    |   8px |
| md    |  16px |
| lg    |  24px |
| xl    |  32px |
| 2xl   |  40px |
| 3xl   |  48px |
| 4xl   |  64px |

Never use arbitrary spacing values.

---

# Grid Spacing

Default gap:

```text id="grid-gap"
24px
```

Card padding:

```text id="card-padding"
24px
```

Section spacing:

```text id="section-spacing"
32px
```

---

# Border Radius System

Small Components

```text id="radius-small"
8px
```

Buttons

```text id="radius-button"
12px
```

Cards

```text id="radius-card"
20px
```

Dialogs

```text id="radius-dialog"
24px
```

Floating Panels

```text id="radius-panel"
28px
```

Pills

```text id="radius-pill"
999px
```

---

# Elevation Levels

Level 0

Flat

---

Level 1

Navigation

Toolbar

---

Level 2

Cards

---

Level 3

Dropdowns

Menus

---

Level 4

Dialogs

---

Level 5

Floating Windows

---

# Glassmorphism System

Every major surface uses premium frosted glass.

Properties:

Blur:

```text id="glass-blur"
24px
```

Opacity:

```text id="glass-opacity"
80%
```

Border:

```text id="glass-border"
1px rgba(255,255,255,0.18)
```

Shadow:

Soft ambient shadow.

---

# Glass Surface Types

## Primary Glass

Used for:

* Navigation
* Sidebar
* Toolbar

---

## Secondary Glass

Used for:

* Cards
* Widgets
* Panels

---

## Floating Glass

Used for:

* Dialogs
* Menus
* Popovers
* Command Palette

Highest elevation.

---

# Blur Levels

| Level  | Blur |
| ------ | ---- |
| None   | 0px  |
| Light  | 8px  |
| Medium | 16px |
| Strong | 24px |
| Ultra  | 40px |

Users can configure blur strength in Settings.

---

# Transparency Levels

| Level       | Opacity |
| ----------- | ------- |
| Solid       | 100%    |
| High        | 95%     |
| Medium      | 85%     |
| Glass       | 75%     |
| Ultra Glass | 60%     |

---

# Shadows

Small

Used for buttons.

Medium

Used for cards.

Large

Used for dialogs.

Extra Large

Used for floating windows.

Shadows should remain soft and never appear harsh.

---

# Icon System

Use:

Flutter icon package

All icons should use:

24px default

Supported sizes:

* 16
* 20
* 24
* 28
* 32
* 48

Icons should inherit the active theme color.

---

# Illustration Style

Illustrations should be:

* Minimal
* Flat
* Rounded
* Friendly
* Colorful

Used for:

* Empty states
* Onboarding
* Error pages
* Success screens

---

# Dividers

Avoid heavy lines.

Preferred divider:

```text id="divider-style"
1px rgba(255,255,255,0.08)
```

Spacing above and below:

16px

---

# Scrollbars

Custom desktop scrollbars.

Width:

```text id="scrollbar-width"
10px
```

Rounded thumb.

Glass-style track.

Auto-hide after inactivity.

---

# Selection Color

Selected text:

Background:

Theme Accent 25%

Text:

White (Dark Mode)

Black (Light Mode)

---

# Focus Ring

Every interactive component displays a visible focus ring.

Width:

```text id="focus-width"
2px
```

Color:

Current Accent Color

Offset:

2px

---

# Cursor Styles

Pointer:

Buttons

Text:

Editors

Move:

Drag-and-drop

Resize:

Panels

Wait:

Loading

Not Allowed:

Disabled controls

---

# Z-Index Scale

| Layer           | Value |
| --------------- | ----- |
| Content         | 1     |
| Sticky Toolbar  | 10    |
| Sidebar         | 20    |
| Dropdown        | 100   |
| Tooltip         | 200   |
| Drawer          | 300   |
| Dialog          | 400   |
| Toast           | 500   |
| Command Palette | 600   |
| Splash Screen   | 1000  |

---

# Desktop Window Design

Window features:

* Rounded Corners
* Custom Title Bar
* Acrylic Background
* Smooth Resize
* Native Window Controls
* Draggable Title Area

The title bar should blend seamlessly with the application's glassmorphism aesthetic.

---

# Design Tokens

All visual values should be exposed as reusable design tokens.

Examples:

```text id="design-tokens"
--radius-card
--spacing-lg
--glass-opacity
--shadow-medium
--color-primary
--color-background
--font-body
--transition-normal
```

Avoid hardcoded values in components.

---

# Component Philosophy

Every UI component must be:

* Reusable
* Theme-aware
* Accessible
* Keyboard friendly
* Responsive
* Animatable
* Independent

Business logic must remain outside UI components.

---

# Performance Guidelines

The design system should prioritize smooth interactions.

Targets:

* 60 FPS animations
* Instant hover states
* Theme switch under 100ms
* Blur rendering optimized for desktop GPUs
* Minimal layout shifts

---

# Acceptance Criteria

The foundational design system is complete when:

* All layout rules are consistently applied.
* The spacing, radius, elevation, and glass systems are standardized.
* Components rely on shared design tokens.
* The application presents a cohesive premium desktop experience inspired by modern operating systems.
* Accessibility and performance considerations are built into the visual foundation.
