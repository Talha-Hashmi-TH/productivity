# 08-Personal-Browser.md (Part 2)

# Privacy & Security

## Overview

The Personal Browser is designed for convenience and productivity rather than replacing a dedicated web browser. It should provide sensible privacy controls while maintaining a secure Flutter desktop architecture.

---

# Privacy Controls

Users can configure:

* Save browsing history
* Save download history
* Save cookies (future)
* Restore previous session
* Remember zoom level
* Enable JavaScript (advanced)
* Enable developer tools

Each option is configurable from **Settings → Browser**.

---

# Private Browsing Mode

Private Browsing (Incognito) opens a temporary browsing session.

Characteristics:

* Does not save browsing history
* Does not save downloads to history
* Does not restore tabs after closing
* Does not store temporary bookmarks

Downloads remain on disk unless manually removed by the user.

The window should display a visual indicator that Private Browsing is active.

---

# Download Manager

The download manager should display:

* File name
* Download source
* File size
* Download progress
* Estimated remaining time
* Current status

Supported actions:

* Pause
* Resume
* Cancel
* Retry
* Open File
* Open Folder
* Remove from History

---

# Download Notifications

Desktop notifications should appear:

* Download started
* Download completed
* Download failed

Clicking the notification opens the Download Manager.

---

# Session Persistence

Persist the following between launches:

* Open tabs
* Active tab
* Window zoom level
* Pinned tabs
* Homepage preference

Do **not** persist private browsing sessions.

---

# Browser Sidebar

Optional collapsible sidebar.

Sections:

* Bookmarks
* History
* Downloads
* Reading List (future)

The last expanded section should be remembered.

---

# Error Pages

Friendly error pages should be shown for:

* No internet connection
* Invalid URL
* Page not found
* SSL errors
* Page load timeout

Each error page should include:

* Explanation
* Retry button
* Open Homepage button

Never expose raw Flutter desktop or Chromium error messages.

---

# Browser Settings

Available options:

General

* Homepage
* Default search engine
* Restore previous session

Privacy

* Clear history
* Clear downloads
* Private browsing

Appearance

* Default zoom
* Show bookmarks bar
* Show status bar

Advanced

* Enable developer tools
* Hardware acceleration (future)

---

# Flutter local persistence Schema

Storage Key:

```text id="browser-storage"
ph_browser
```

Structure:

```json id="browser-storage-json"
{
  "version": 1,
  "bookmarks": [],
  "history": [],
  "downloads": [],
  "sessions": {
    "tabs": [],
    "activeTab": null
  },
  "preferences": {
    "homepage": "default",
    "searchEngine": "DuckDuckGo",
    "restoreSession": true,
    "defaultZoom": 100
  }
}
```

---

# Keyboard Shortcuts

| Shortcut         | Action            |
| ---------------- | ----------------- |
| Ctrl + T         | New Tab           |
| Ctrl + W         | Close Tab         |
| Ctrl + Shift + T | Reopen Closed Tab |
| Ctrl + L         | Focus Address Bar |
| Ctrl + F         | Find in Page      |
| Ctrl + R         | Reload Page       |
| Ctrl + +         | Zoom In           |
| Ctrl + -         | Zoom Out          |
| Ctrl + 0         | Reset Zoom        |
| Alt + Left       | Back              |
| Alt + Right      | Forward           |
| F11              | Fullscreen        |

---

# Performance Targets

* Open new tab in under 300ms
* Bookmark operations complete instantly
* History updates without blocking the UI
* Restore 20-tab session in under 2 seconds
* Maintain smooth scrolling and navigation at 60 FPS

---

# Error Handling

The browser module should recover gracefully from:

* Failed page loads
* Invalid URLs
* Interrupted downloads
* Missing session data
* Corrupted bookmark storage

Recovery should never require restarting the application.

---

# Accessibility

The browser must support:

* Full keyboard navigation
* Screen readers
* High contrast themes
* Adjustable zoom
* Visible focus outlines

Reader Mode should also support increased line spacing and larger font sizes.

---

# Future Enhancements

Potential future additions:

* Reading List
* Tab Groups
* Split View
* Vertical Tabs
* Extension support (limited)
* Password manager
* Built-in ad blocker
* Website permissions manager
* Picture-in-Picture support
* Profile switching

---

# Acceptance Criteria

The Personal Browser is complete when:

* Users can browse the web in multiple tabs.
* Navigation controls function correctly.
* Bookmarks, history, and downloads persist locally.
* Reader Mode and Find in Page work reliably.
* Private Browsing does not retain session data.
* Session restore behaves according to user preferences.
* Keyboard shortcuts are implemented.
* Error pages provide clear recovery actions.
* Security best practices for Flutter desktop are followed.
* Performance and accessibility targets are achieved.
