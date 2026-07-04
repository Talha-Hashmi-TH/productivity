# 04-Onboarding-and-Splash.md

# Overview

The onboarding experience should create an excellent first impression while helping users personalize Productivity Hub before they begin using it.

The onboarding process must feel modern, elegant, and lightweight. Users should be able to complete it in under two minutes.

The onboarding flow is shown only on the first launch unless the user chooses to reset it from Settings.

---

# Objectives

The onboarding process should:

* Introduce the application
* Explain the main features
* Allow personalization
* Configure default settings
* Initialize Flutter local persistence
* Prepare the Dashboard

---

# User Journey

```text
Application Launch
        │
        ▼
Splash Screen
        │
        ▼
Welcome Screen
        │
        ▼
Feature Overview
        │
        ▼
Choose Theme
        │
        ▼
Choose Accent Color
        │
        ▼
Choose Default Note Type
        │
        ▼
Notification Preferences
        │
        ▼
Finish Setup
        │
        ▼
Dashboard
```

---

# Splash Screen

## Duration

Minimum:

2 seconds

Maximum:

4 seconds

Skip automatically after initialization.

---

# Layout

Centered Application Logo

Application Name

Loading Indicator

Version Number

Background Gradient

Glass Blur

---

# Splash Animation

Sequence

Logo fades in

↓

Logo scales slightly

↓

Application title appears

↓

Loading indicator animates

↓

Background gradient slowly moves

↓

Fade to onboarding

Animation duration:

Approximately 2 seconds

---

# Loading Tasks

During splash screen initialize:

* Theme
* Flutter local persistence
* Application Settings
* Search Index
* User Preferences
* Window State
* Feature Modules

If onboarding has already been completed, navigate directly to the Dashboard.

---

# Welcome Screen

## Purpose

Introduce the application.

---

## Content

Application Logo

Welcome message

Short description

Primary Button

"Get Started"

Secondary Button

"Skip Setup"

---

# Feature Introduction

Present the application's core modules as animated cards.

Cards:

* Daily Task Manager
* Notes
* Personal Browser
* Brain Games
* QR Generator
* Themes

Each card includes:

* Icon
* Title
* One-line description

Users can swipe horizontally or use Next/Previous buttons.

---

# Theme Selection

Allow the user to preview and choose one of the twenty built-in themes.

Display:

* Theme preview card
* Theme name
* Light preview
* Dark preview

Selection updates the interface instantly.

Default:

Ocean Blue

---

# Accent Color Selection

Display a grid of preset accent colors.

Include:

* Blue
* Cyan
* Emerald
* Green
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

Also provide a custom color picker.

Live preview updates immediately.

---

# Theme Mode

Allow users to choose:

* Light
* Dark
* Follow System

Show a preview for each option.

Default:

Follow System

---

# Default Note Editor

Ask which editor should open by default.

Options:

* Markdown Editor
* Rich Text Editor

Users can change this later in Settings.

---

# Font Size

Allow users to select:

* Small
* Medium
* Large

Provide a live preview.

Default:

Medium

---

# UI Density

Options:

* Comfortable
* Standard
* Compact

Display preview cards.

Default:

Standard

---

# Notification Preferences

Ask whether desktop notifications should be enabled.

Examples:

* Task reminders
* Daily summary
* Due today alerts
* Brain game reminders

Users can enable or disable each category individually.

Default:

Enabled

---

# Privacy Notice

Briefly explain:

* No account required
* No cloud storage
* Data remains on the device
* Offline-first design

Include a checkbox acknowledging the information.

---

# Flutter local persistence Initialization

On completion of onboarding:

Create default storage namespaces if they do not exist:

* ph_settings
* ph_tasks
* ph_notes
* ph_note_folders
* ph_browser
* ph_games
* ph_qr
* ph_dashboard
* ph_notifications
* ph_search

Initialize each with default values.

---

# Completion Screen

Display:

✓ Setup Complete

Welcome message

Summary of selected preferences

Primary Button:

"Open Productivity Hub"

---

# Dashboard Entry Animation

On first launch:

* Fade out onboarding
* Expand application logo
* Transition to Dashboard
* Highlight key interface elements with optional tooltips

---

# Optional Guided Tour

Offer an optional interactive tour covering:

* Sidebar navigation
* Dashboard widgets
* Creating a task
* Creating a note
* Opening the browser
* Accessing Settings

Users can:

* Start tour
* Skip
* Replay later from Settings

---

# Progress Indicator

Display onboarding progress at the bottom.

Example:

```text
●──●──●──○──○──○
```

Each completed step animates smoothly.

---

# Navigation Controls

Each onboarding page includes:

* Back
* Next
* Skip (where appropriate)
* Finish (final step)

Prevent users from advancing if required selections have not been made.

---

# Accessibility

The onboarding flow must support:

* Keyboard navigation
* Screen readers
* High contrast mode
* Reduced motion
* Large text scaling

All interactive elements must have accessible labels.

---

# Error Handling

If Flutter local persistence initialization fails:

* Show a clear error message
* Retry automatically once
* Offer a manual retry button
* Do not proceed until initialization succeeds

---

# First-Launch Flags

Store the following values:

```json
{
  "onboardingCompleted": true,
  "appVersion": "1.0.0",
  "firstLaunchDate": "",
  "lastOpened": ""
}
```

These values determine whether onboarding should be shown again.

---

# Success Criteria

The onboarding experience is successful if the user:

* Understands the application's core features
* Personalizes the interface
* Selects preferred defaults
* Completes setup in under two minutes
* Enters the Dashboard with all required Flutter local persistence initialized
* Can revisit onboarding preferences later through Settings
