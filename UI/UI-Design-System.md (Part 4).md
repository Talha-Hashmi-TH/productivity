# 12-UI-Design-System.md (Part 4)

# Motion Design & Microinteractions

## Overview

Motion should make the interface feel responsive, elegant, and intuitive. Animations must reinforce user actions rather than distract from them.

The design language is inspired by:

* iOS
* macOS
* Windows 11 Fluent Design

Animations should feel smooth, lightweight, and consistent throughout the application.

---

# Motion Principles

Every animation should satisfy the following principles:

* Purposeful
* Predictable
* Fast
* Smooth
* Interruptible
* Accessible

Users with **Reduced Motion** enabled should receive simplified or disabled non-essential animations.

---

# Animation Timing

| Animation        | Duration |
| ---------------- | -------- |
| Instant Feedback | 75ms     |
| Hover            | 100ms    |
| Button Press     | 120ms    |
| Theme Change     | 100ms    |
| Card Hover       | 150ms    |
| Dialog           | 250ms    |
| Sidebar          | 250ms    |
| Drawer           | 280ms    |
| Page Transition  | 300ms    |
| Toast            | 250ms    |
| Splash Fade      | 500ms    |

---

# Animation Easing

Standard easing:

```text id="standard-easing"
ease-out
```

Recommended easing curves:

* Ease In
* Ease Out
* Ease In-Out
* Spring (interactive elements)

Avoid bouncy animations unless specifically used for achievements or celebrations.

---

# Hover Animations

Interactive components should respond immediately.

Examples:

Buttons:

* Elevation increase
* Slight brightness increase
* Shadow enhancement

Cards:

* Translate upward by 2–4px
* Increase shadow slightly

Icons:

* Accent color transition
* Scale to 105%

---

# Button Interactions

Default

↓

Hover

↓

Pressed

↓

Release

Animation includes:

* Scale: 100% → 97% → 100%
* Shadow adjustment
* Ripple (optional)

---

# Card Interactions

Hover:

* Elevation increases
* Glass opacity increases slightly
* Border becomes more visible

Click:

* Quick scale to 98%
* Return to original size

---

# Sidebar Animation

Collapse:

300px → 80px

Expand:

80px → 300px

Icons remain visible during transition.

Text fades smoothly.

---

# Dialog Animation

Opening:

* Fade In
* Scale 95% → 100%

Closing:

* Fade Out
* Scale 100% → 95%

Background blur should animate simultaneously.

---

# Drawer Animation

Slide direction:

* Left
* Right
* Bottom

Opacity:

0 → 100%

Duration:

280ms

---

# Toast Animation

Appears by:

* Fade In
* Slide Up

Dismiss:

* Fade Out
* Slide Down

---

# Tooltip Animation

Fade:

0 → 100%

Translate:

4px upward

Duration:

150ms

---

# Page Transitions

Module switching should use subtle transitions.

Recommended:

* Fade
* Slight horizontal movement (8–12px)
* Preserve scroll position where appropriate

Avoid dramatic transitions.

---

# Theme Switching

Changing themes should animate:

* Background colors
* Accent colors
* Borders
* Shadows
* Glass opacity

Transition duration:

100ms

The UI should never flash or reload.

---

# Loading Indicators

Supported loading styles:

* Circular Spinner
* Linear Progress Bar
* Skeleton Loader
* Shimmer Placeholder

Use skeleton loaders for content that requires more than 300ms to load.

---

# Skeleton Loader

Variants:

* Text
* Card
* List
* Table
* Dashboard Widget
* Notes Preview

Animation:

Subtle shimmer moving left to right.

---

# Empty States

Every module must provide an informative empty state.

Structure:

* Illustration
* Title
* Description
* Primary Action
* Secondary Action (optional)

Example:

**Tasks**

Illustration

Title:

> No tasks yet

Description:

> Create your first task to start organizing your day.

Button:

**Create Task**

---

# Success States

Examples:

* Task completed
* Note saved
* QR generated
* Backup completed

Feedback:

* Success icon
* Accent animation
* Optional toast notification

---

# Error States

Display:

* Friendly icon
* Clear title
* Explanation
* Recovery action

Never expose raw error messages from Flutter desktop or the underlying runtime.

---

# Drag-and-Drop Feedback

When dragging:

* Reduce opacity to 80%
* Increase shadow
* Show insertion indicator
* Highlight valid drop targets

---

# Keyboard Focus

Focus should be clearly visible.

Requirements:

* 2px accent outline
* Rounded corners
* High contrast
* No clipping

---

# Window Resize Behavior

Supported minimum size:

```text id="window-min-size"
1200 × 800
```

Recommended size:

```text id="window-default-size"
1440 × 900
```

Large displays should expand content gracefully without stretching components excessively.

---

# Responsive Desktop Layout

Breakpoints:

| Width       | Layout            |
| ----------- | ----------------- |
| ≥1920px     | Spacious          |
| 1600–1919px | Default           |
| 1400–1599px | Compact           |
| 1200–1399px | Minimum Supported |

Layouts below 1200px are not officially supported in Version 1.

---

# Performance Guidelines

Animation targets:

* 60 FPS
* Minimal layout reflow
* GPU-accelerated transforms
* Hardware-accelerated opacity changes

Prefer animating:

* Transform
* Opacity

Avoid animating:

* Width
* Height
* Top
* Left

unless absolutely necessary.

---

# Accessibility

Reduced Motion Mode:

* Disable non-essential animations
* Remove parallax effects
* Replace animated transitions with fades
* Preserve functional feedback

High Contrast Mode:

* Increase border visibility
* Remove transparency if needed
* Strengthen focus outlines

Screen Reader Support:

* All interactive elements require accessible labels.
* Dynamic updates should use appropriate live regions.
* Decorative animations should be ignored by assistive technologies.

---

# Design Token Reference

Core token categories:

```text id="token-reference"
Colors
Typography
Spacing
Radius
Elevation
Shadows
Glass
Opacity
Motion
Animation
Borders
Icons
Z-Index
Breakpoints
Transitions
```

All tokens should be centralized in a shared theme package.

---

# UI Consistency Rules

The application must follow these global rules:

* Use 8-point spacing consistently.
* Maintain uniform border radii.
* Avoid more than three elevation levels within a single view.
* Use semantic colors instead of hardcoded values.
* Keep visual hierarchy clear with typography and spacing.
* Ensure all modules share the same interaction patterns.

---

# Quality Assurance Checklist

Before release, verify:

* All themes render correctly.
* Light and Dark modes are complete.
* Glass effects are consistent.
* Animations remain smooth at 60 FPS.
* Keyboard navigation covers every interactive element.
* Focus states are visible.
* Screen reader labels are present.
* Responsive layouts function at all supported widths.
* No visual regressions exist across modules.

---

# Design System Acceptance Criteria

The UI Design System is complete when:

* A unified visual language is implemented across the application.
* Design tokens control colors, spacing, typography, motion, and elevation.
* Twenty built-in themes support Light, Dark, and High Contrast modes.
* Every reusable component follows the shared design guidelines.
* Motion design is consistent, performant, and accessible.
* Glassmorphism is applied consistently without compromising readability.
* Desktop layouts adapt gracefully across supported resolutions.
* Accessibility requirements meet modern desktop application standards.
* The design system can be used as the single source of truth for all future UI development.

---

# Future Enhancements

Potential additions for future versions:

* Dynamic wallpaper-based theming
* Automatic accent color extraction
* Theme marketplace
* Custom icon packs
* Advanced animation presets
* User-created themes with import/export
* Multiple dashboard layout presets
* Adaptive typography scaling
* Multi-window workspace layouts
* Plugin-based component extensions

---

# Conclusion

This Design System establishes the visual and interaction foundation for Productivity Hub. By standardizing layout, components, motion, accessibility, and theming, it ensures a polished, cohesive, and maintainable desktop experience that scales as new features are added.

It serves as the authoritative reference for designers, developers, and AI coding assistants implementing the application.
