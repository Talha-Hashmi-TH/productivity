# 02-Application-Architecture.md

# Application Architecture

## Overview

Productivity Hub follows a modular, scalable, feature-first architecture designed for long-term maintainability. Every major feature is isolated into its own module with clearly defined responsibilities.

The application must remain responsive even as additional modules are introduced in future releases.

---

# Technology Stack

## Frontend

* React 19
* Vite
* TypeScript

---

## Desktop

* Electron
* Electron Builder

---

## Styling

* TailwindCSS
* CSS Variables
* Framer Motion

---

## Icons

* Lucide React

---

## State Management

React Context + Reducers

Future migration should be possible to:

* Zustand
* Redux Toolkit

without major refactoring.

---

## Storage

Local Storage

No backend.

No database.

No cloud synchronization.

---

# High-Level Architecture

```text
Electron
│
├── Main Process
│
├── Preload
│
└── Renderer (React)
      │
      ├── UI Components
      ├── Pages
      ├── Feature Modules
      ├── Services
      ├── Hooks
      ├── Utilities
      └── Local Storage
```

---

# Electron Architecture

## Main Process

Responsibilities

* Create application window
* Window controls
* IPC
* File dialogs
* Browser integration
* Native menus
* Notifications
* App lifecycle
* Auto updates (future)

Renderer must never access Node APIs directly.

---

## Preload Process

Acts as the secure bridge between Renderer and Main Process.

Expose only approved APIs.

Example:

* Open File
* Save File
* Window Controls
* Notifications
* Browser APIs

No unrestricted Node access.

---

## Renderer Process

Contains the complete user interface.

Responsibilities:

* Pages
* Components
* Routing
* Local Storage
* Themes
* User interactions
* State management

---

# Folder Structure

```text
src/
│
├── assets/
│
├── components/
│   ├── buttons/
│   ├── cards/
│   ├── dialogs/
│   ├── layout/
│   ├── navigation/
│   ├── forms/
│   ├── editor/
│   └── common/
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
├── hooks/
│
├── layouts/
│
├── pages/
│
├── providers/
│
├── services/
│
├── storage/
│
├── themes/
│
├── types/
│
├── utils/
│
└── App.tsx
```

---

# Feature Module Structure

Each feature follows the same internal layout.

Example:

```text
tasks/
│
├── components/
├── hooks/
├── pages/
├── services/
├── storage/
├── types/
├── utils/
└── index.ts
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

Use React Router.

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

# IPC Communication

Renderer communicates with Electron Main Process using secure IPC channels.

Allowed operations include:

* Open file picker
* Save file dialog
* Window controls
* Notifications
* Browser events

All IPC channels must be validated.

---

# Security Model

Disable:

* Remote module
* Node integration in renderer
* Unrestricted IPC
* Arbitrary code execution

Enable:

* Context isolation
* Sandboxed renderer
* Content Security Policy
* Input validation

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
* Local Storage operations under 50ms
* Lazy-load heavy modules where practical

---

# Coding Standards

* Strict TypeScript
* Functional React components
* Custom hooks for reusable logic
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
* Manual testing for Electron-specific functionality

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
