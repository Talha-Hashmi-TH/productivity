# 02-Application-Architecture.md

# Application Architecture

## Overview

Productivity Hub follows a modular, scalable, feature-first architecture designed for long-term maintainability. Every major feature is isolated into its own module with clearly defined responsibilities.

The application must remain responsive even as additional modules are introduced in future releases.

---

# Technology Stack

## App Framework

* Flutter desktop for Windows
* Dart
* Material 3 foundations with custom desktop widgets

---

## Desktop Windowing

* Flutter Windows desktop embedding
* `window_manager` or equivalent package for frameless windows, sizing, drag regions, and native window controls
* `bitsdojo_window` may be used if it better fits the custom title bar implementation

---

## Styling

* Flutter ThemeData and custom design tokens
* Reusable widgets for glassmorphism, spacing, typography, and surfaces
* Flutter implicit and explicit animations

---

## Icons

* Lucide Flutter or another consistent Flutter icon package

---

## State Management

Use a Flutter-native state approach. The initial implementation may use Provider, Riverpod, or ChangeNotifier as long as feature modules remain isolated and migration remains straightforward.

---

## Storage

Flutter local persistence only. Use desktop-safe local storage such as shared_preferences, Hive, Isar, SQLite, or JSON files in the app data directory depending on feature needs.

No backend.

No database server.

No cloud synchronization.

---

# High-Level Architecture

```text
Flutter Windows Desktop App
│
├── main.dart
├── App bootstrap
├── Window manager service
├── Routing / Navigation
├── Feature modules
├── Shared UI widgets
├── Local persistence services
└── Native platform integrations
```

---

# Flutter Desktop Architecture

## App Bootstrap

Responsibilities:

* Initialize Flutter bindings
* Initialize local persistence
* Configure the frameless Windows desktop window
* Restore last window size, position, and maximized state
* Register services and state providers
* Start the application shell

---

## Window Manager Service

Responsibilities:

* Create and configure the Windows desktop window
* Hide the default OS title bar to enable a custom title bar
* Expose minimize, maximize/restore, close, and drag actions
* Persist and restore window bounds
* Handle Windows-specific styling such as rounded corners, acrylic, mica, or blur where supported

The agent should implement these behaviors through Flutter desktop packages and Windows platform APIs only when necessary. Do not introduce a web-based desktop shell, Node runtime dependencies or preload scripts.

---

## Presentation Layer

Contains the complete Flutter user interface.

Responsibilities:

* Screens
* Widgets
* Routing
* Themes
* User interactions
* Custom title bar
* State management bindings

---

## Persistence Layer

Responsibilities:

* Read and write all local user data
* Version stored schemas
* Migrate older local data safely
* Recover gracefully from corrupted local files or values

---

# Folder Structure

```text
lib/
│
├── main.dart
├── app.dart
├── core/
│   ├── window/
│   ├── storage/
│   ├── routing/
│   ├── theme/
│   └── utils/
│
├── shared/
│   ├── widgets/
│   ├── layout/
│   ├── icons/
│   └── animations/
│
├── features/
│   ├── dashboard/
│   ├── tasks/
│   ├── notes/
│   ├── browser/
│   ├── games/
│   ├── qr/
│   └── settings/
│
└── l10n/
```

---

# Feature Module Structure

Each feature follows the same internal layout.

Example:

```text
tasks/
│
├── data/
├── domain/
├── presentation/
│   ├── screens/
│   └── widgets/
├── state/
└── tasks_feature.dart
```

Every module should be self-contained.

---

# Application Layout

```text
App
│
├── Splash
│
├── Onboarding
│
└── Main Layout
      │
      ├── Title Bar
      ├── Sidebar
      ├── Toolbar
      ├── Content
      └── Status Bar
```

---

# Routing

Use Flutter Router.

Main routes:

* Dashboard
* Tasks
* Notes
* Browser
* Brain Games
* QR Generator
* Settings

Unknown routes redirect to Dashboard.

---

# Shared Components

Reusable UI components include:

* Button
* Input
* Search
* Card
* Modal
* Toast
* Sidebar
* Toolbar
* Tabs
* Dropdown
* Context Menu
* Dialog
* Empty State
* Progress Bar
* Theme Picker

Components must never contain business logic.

---

# Services Layer

Services handle application logic.

Examples:

TaskService

Responsible for:

* Create task
* Edit task
* Delete task
* Search task
* Sort task

NotesService

Responsible for:

* Save note
* Export note
* Search
* Import
* Categories

QRService

Responsible for:

* Generate QR
* Download QR
* History

BrowserService

Responsible for:

* Tabs
* Bookmarks
* History
* Downloads

---

# Storage Layer

Every feature owns its own storage helper.

Example

tasksStorage.ts

Responsible for

* Load tasks

* Save tasks

* Delete tasks

* Backup

No feature should directly manipulate another feature's storage.

---

# Utilities

Common helper functions.

Examples

* Date formatting
* Time formatting
* UUID generation
* Debounce
* Search helpers
* Theme helpers
* Export helpers
* Validation

Utilities must remain pure functions.

---

# State Management

Global state should contain only shared application data.

Examples:

* Theme
* Sidebar state
* Notifications
* Settings
* Current route

Feature-specific data should remain inside each module.

---

# Error Handling

Every module should gracefully recover from failures.

Requirements:

* No application crashes
* User-friendly messages
* Retry options
* Safe defaults
* Error logging (development only)

---

# Native Platform Integration

Flutter should access desktop capabilities through well-scoped services and plugins.

Allowed operations include:

* Open file picker
* Save file dialog
* Window controls
* Notifications
* Browser events

Each platform integration must validate inputs, handle failures gracefully, and expose a small Dart API to feature modules.

---

# Security Model

Disable or avoid:

* Arbitrary code execution
* Unvalidated platform-channel calls
* Loading untrusted local files into privileged views
* Broad filesystem access when a narrower picker or app-data path is sufficient

Enable:

* Input validation
* Safe defaults
* Least-privilege platform integrations
* Secure WebView configuration for the Personal Browser module
* User-friendly error handling

Security takes priority over convenience.

---

# Logging

Development mode:

* Console logging enabled
* Error stack traces available

Production mode:

* Minimal logging
* No sensitive data exposed
* Friendly user messages

---

# Performance Goals

* Initial render under 2 seconds
* Route changes under 150ms
* Theme switching under 100ms
* Flutter local persistence operations under 50ms
* Lazy-load heavy modules where practical

---

# Coding Standards

* Strict Dart
* Functional Flutter components
* Custom controllers, services, and helpers for reusable logic
* No duplicated business logic
* Small reusable functions
* Consistent file naming
* Feature-first organization

---

# Testing Strategy

Recommended testing levels:

* Unit tests for utilities
* Component tests for reusable UI
* Integration tests for feature workflows
* Manual testing for Flutter desktop-specific functionality

---

# Scalability

The architecture should allow future modules to be added without restructuring the project.

Examples of future modules:

* Calendar
* Habit Tracker
* Finance Manager
* Password Vault
* Whiteboard
* Mind Maps
* Pomodoro Timer
* AI Assistant
* Cloud Sync

Each new module should plug into the existing navigation, storage, and theme systems with minimal changes.
