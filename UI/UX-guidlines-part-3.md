# 01-UI-UX-Guidelines.md (Part 3)

# Theme System

## Overview

Productivity Hub must include a powerful personalization system that allows users to completely customize the application's appearance while maintaining visual consistency.

The theme engine should be fast, lightweight, and update the entire interface instantly without requiring an application restart.

---

# Theme Engine Goals

The theme engine must support:

* Instant theme switching
* Light Mode
* Dark Mode
* System Theme Detection
* Custom Accent Colors
* Glass Transparency Control
* Animation Speed Control
* UI Density Options
* Font Scaling
* Persistent theme storage

All preferences must be stored in Flutter local persistence.

---

# Theme Structure

Each theme consists of:

```text
Theme
│
├── Primary Color
├── Secondary Color
├── Accent Color
├── Background
├── Surface
├── Card
├── Border
├── Text Primary
├── Text Secondary
├── Success
├── Warning
├── Error
├── Info
└── Shadow Colors
```

---

# Theme Switching

Switching themes should:

* Animate over 200ms
* Preserve current page state
* Preserve open dialogs
* Preserve scroll positions
* Never flash white during transition

---

# Available Theme Modes

## Light

Bright surfaces

Soft shadows

High readability

---

## Dark

Dark backgrounds

Muted cards

Reduced eye strain

---

## System

Automatically follows operating system preference.

Updates immediately when the operating system theme changes.

---

# Premium Theme Collection

The application ships with twenty professionally designed themes.

---

## Theme 1

**Ocean Blue**

Primary

`#2563EB`

Accent

`#3B82F6`

Background

Very Light Blue

---

## Theme 2

**Emerald**

Primary

`#059669`

Accent

`#10B981`

Background

Mint White

---

## Theme 3

**Royal Purple**

Primary

`#7C3AED`

Accent

`#8B5CF6`

Background

Lavender White

---

## Theme 4

**Sunset Orange**

Primary

`#EA580C`

Accent

`#F97316`

Background

Warm Cream

---

## Theme 5

**Ruby Red**

Primary

`#DC2626`

Accent

`#EF4444`

Background

Soft Rose

---

## Theme 6

**Rose Pink**

Primary

`#DB2777`

Accent

`#EC4899`

Background

Pink White

---

## Theme 7

**Golden Amber**

Primary

`#D97706`

Accent

`#F59E0B`

Background

Ivory

---

## Theme 8

**Forest Green**

Primary

`#166534`

Accent

`#22C55E`

Background

Forest Mist

---

## Theme 9

**Midnight**

Primary

`#1E293B`

Accent

`#334155`

Background

Deep Slate

---

## Theme 10

**Arctic Ice**

Primary

`#0891B2`

Accent

`#06B6D4`

Background

Ice White

---

## Theme 11

**Lavender Dream**

Primary

`#8B5CF6`

Accent

`#A78BFA`

Background

Soft Lavender

---

## Theme 12

**Crimson Night**

Primary

`#B91C1C`

Accent

`#EF4444`

Background

Charcoal

---

## Theme 13

**Mint Fresh**

Primary

`#10B981`

Accent

`#34D399`

Background

Pale Mint

---

## Theme 14

**Chocolate**

Primary

`#92400E`

Accent

`#B45309`

Background

Coffee Cream

---

## Theme 15

**Graphite**

Primary

`#374151`

Accent

`#6B7280`

Background

Neutral Gray

---

## Theme 16

**Neon Cyan**

Primary

`#06B6D4`

Accent

`#22D3EE`

Background

Dark Navy

---

## Theme 17

**Galaxy**

Primary

`#4338CA`

Accent

`#6366F1`

Background

Cosmic Black

---

## Theme 18

**Coral**

Primary

`#F43F5E`

Accent

`#FB7185`

Background

Peach White

---

## Theme 19

**Lime Energy**

Primary

`#65A30D`

Accent

`#84CC16`

Background

Light Lime

---

## Theme 20

**Obsidian**

Primary

`#111827`

Accent

`#4B5563`

Background

Black Glass

---

# Theme Preview Screen

The Settings page should include a visual theme gallery displaying:

* Theme name
* Color preview
* Light mode preview
* Dark mode preview
* "Apply" button
* Current selection indicator

Users can preview a theme before applying it.

---

# Accent Color Customization

In addition to predefined themes, users can select a custom accent color from a color picker.

Supported presets include:

* Blue
* Cyan
* Green
* Emerald
* Lime
* Yellow
* Orange
* Red
* Rose
* Pink
* Purple
* Indigo
* Teal
* Gray

A custom HEX color option should also be available.

---

# UI Density

Users can choose:

## Comfortable

Large spacing

Ideal for touch devices and readability.

---

## Standard

Balanced layout.

(Default)

---

## Compact

Reduced spacing

More content visible

Ideal for power users.

---

# Glass Material System

The application uses three material levels.

## Glass Light

* Light blur
* Low opacity
* Minimal shadow

Used for:

* Toolbars
* Search bar

---

## Glass Medium

* Medium blur
* Medium opacity
* Soft border

Used for:

* Cards
* Sidebar
* Floating panels

---

## Glass Heavy

* Strong blur
* Frosted appearance
* Higher elevation

Used for:

* Dialogs
* Command Palette
* Settings overlays

---

# Flutter Design Tokens

The application should expose all visual properties as centralized Flutter design tokens through ThemeData, ThemeExtension, and shared constants.

Examples:

* Primary Color
* Accent Color
* Background Color
* Surface Color
* Card Color
* Border Color
* Text Color
* Radius
* Shadow Size
* Blur Strength
* Animation Duration
* Font Size Scale

This ensures consistent styling and enables instant theme updates.

---

# Icon Color Rules

Icons inherit the current text color by default.

Exceptions:

* Success actions → Success color
* Warning actions → Warning color
* Error actions → Error color
* Active navigation → Accent color
* Disabled controls → Muted gray

---

# Window Styling (Flutter Desktop Windows)

The application should be a Flutter desktop Windows app with a custom frameless window and a Flutter-rendered title bar. Do not implement the shell with a web-based desktop wrapper.

Requirements:

* Hide the default Windows title bar/frame through a Flutter desktop window-management package.
* Build a reusable custom title bar widget in Flutter.
* Provide a clearly defined draggable region that does not conflict with buttons, tabs, search, or text fields.
* Implement Windows-native minimize, maximize/restore, and close actions.
* Support double-click on the draggable title area to maximize or restore the window.
* Show hover, pressed, focused, inactive-window, and disabled states for title-bar controls.
* Keep the close button visually distinct and consistent with Windows expectations.
* Blend the title bar with the glassmorphism design using app design tokens, mica/acrylic/blur where supported, and a safe fallback solid surface.
* Respect light, dark, and system themes.
* Preserve accessibility labels, keyboard focus, and high-contrast readability for every title-bar control.
* Rounded window corners should be enabled where supported by Windows.
* Remember last window size and position.
* Restore maximized state on launch.

Agent implementation guidance:

* Create a dedicated window manager service that owns window initialization, drag behavior, native button actions, window-bound persistence, and platform-specific effects.
* Create the title bar as a shared Flutter widget used by the main app shell, not as feature-specific UI.
* Keep title-bar layout values such as height, spacing, icon size, and colors in design tokens.
* Test title-bar behavior on Windows desktop, including drag, double-click maximize, Snap Layout compatibility where possible, and correct button hit targets.

---

# Theme Persistence

All appearance settings must be saved locally.

Persist the following:

* Selected theme
* Theme mode (Light/Dark/System)
* Custom accent color
* Font size
* UI density
* Glass transparency level
* Animation preference
* Sidebar collapsed state

On application startup, the theme should load before rendering the main UI to prevent flickering.

---

# Accessibility & Contrast

Every built-in theme must meet recommended contrast guidelines for text and interactive elements.

Additional accessibility options:

* High contrast mode
* Reduced transparency
* Reduced motion
* Increased font size
* Color-independent status indicators (icons + labels)

---

# Animation Preferences

Users can choose between:

* Full Animations
* Reduced Animations
* No Animations

These settings should affect transitions, hover effects, and page changes without altering application functionality.

---

# Final UI Requirements Checklist

The interface must provide:

* Premium desktop aesthetic
* Apple-inspired glass effects
* Smooth 60 FPS animations
* Consistent spacing and typography
* Theme-aware reusable components
* Instant theme switching
* Full keyboard accessibility
* Responsive desktop layouts
* Persistent user preferences
* Professional visual polish suitable for a flagship productivity application
