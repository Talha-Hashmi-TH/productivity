# 10-QR-Generator.md

# QR Generator Module

## Overview

The QR Generator module enables users to create, customize, save, organize, scan, and export QR codes completely offline. It is designed to support both everyday personal use and professional workflows.

All generated QR codes and user preferences are stored locally.

---

# Objectives

The QR Generator should allow users to:

* Generate QR codes instantly
* Customize appearance
* Save QR history
* Scan existing QR codes
* Export in multiple formats
* Reuse previous QR codes
* Work completely offline

---

# Core Features

* QR Code Generation
* QR Scanner
* QR History
* Templates
* Custom Colors
* Logo Support
* Error Correction Levels
* Batch Generation
* Export
* Print

---

# Module Layout

```text id="qr-layout"
┌─────────────────────────────────────────────────────────────┐
│ Toolbar                                                    │
├──────────────┬──────────────────────────────────────────────┤
│ QR Types     │ Generator Workspace                         │
│              │                                              │
│              │                                              │
│              │                                              │
├──────────────┴──────────────────────────────────────────────┤
│ Preview • History • Export                                 │
└─────────────────────────────────────────────────────────────┘
```

---

# Supported QR Types

Version 1 supports:

* Plain Text
* Website URL
* Email
* Phone Number
* SMS
* Wi-Fi Network
* Contact (vCard)
* Geographic Location
* Calendar Event

Future versions may add payment QR formats.

---

# Plain Text QR

Fields:

* Text Content

Maximum length depends on QR version and error correction level.

---

# Website URL

Fields:

* URL

Validation:

* Automatically prepend `https://` when omitted (optional setting).
* Validate URL format before generation.

---

# Email QR

Fields:

* Email Address
* Subject
* Message

Generates a standard `mailto:` QR.

---

# Phone QR

Fields:

* Phone Number

Generates a `tel:` QR.

---

# SMS QR

Fields:

* Phone Number
* Message

Generates an `sms:` QR.

---

# Wi-Fi QR

Fields:

* Network Name (SSID)
* Password
* Security Type

Supported security:

* WPA/WPA2
* WEP
* Open

Allow users to hide/show the password while editing.

---

# Contact QR (vCard)

Fields:

* First Name
* Last Name
* Company
* Job Title
* Phone
* Email
* Website
* Address
* Notes

Generate a standards-compliant vCard QR.

---

# Location QR

Fields:

* Latitude
* Longitude
* Optional Label

Generate a geo-location QR.

---

# Calendar Event QR

Fields:

* Event Title
* Start Date
* End Date
* Location
* Description

Generate a calendar-compatible event QR.

---

# QR Preview

Display a live preview that updates instantly as the user edits fields.

Preview actions:

* Zoom
* Fullscreen
* Copy to Clipboard
* Save
* Print

---

# Customization

Users may customize:

* Foreground Color
* Background Color
* Rounded Modules
* Square Modules
* Dot Style
* Corner Style
* Margin
* Size

Changes update the preview immediately.

---

# Theme Integration

Default QR colors adapt to the application's active theme.

Users can override colors for individual QR codes.

---

# Logo Support

Allow users to place a logo at the center of the QR code.

Supported formats:

* PNG
* SVG
* JPG

Automatically adjust error correction recommendations when a logo is added.

---

# Error Correction Levels

Support:

* L (Low)
* M (Medium)
* Q (Quartile)
* H (High)

Display a short explanation of each level.

Default:

M (Medium)

---

# Batch Generation

Users may generate multiple QR codes from:

* CSV
* JSON
* Manual list

Each generated QR appears in a batch preview.

Supported batch actions:

* Export All
* Print All
* Save All

---

# QR History

Every generated QR code is stored locally.

History displays:

* QR Type
* Preview Thumbnail
* Creation Date
* Favorite Indicator

Actions:

* Open
* Duplicate
* Export
* Delete
* Favorite

---

# Favorites

Users may mark frequently used QR codes as favorites.

Favorites appear at the top of the History view.

---

# QR Scanner

If a compatible desktop camera is available, users may scan QR codes directly.

Scanner features:

* Live camera preview
* Automatic detection
* Manual image upload
* Scan history

Recognized QR types should open the appropriate action or display decoded content.

---

# Export

Supported formats:

* PNG
* SVG
* PDF

Users may export:

* Current QR
* Selected QR codes
* Entire batch

---

# Printing

Print options:

* Single QR
* Multiple QR codes per page
* Labels
* Page size
* Margins

Provide a print preview before printing.

---

# Keyboard Shortcuts

| Shortcut | Action             |
| -------- | ------------------ |
| Ctrl + N | New QR             |
| Ctrl + S | Save QR            |
| Ctrl + E | Export QR          |
| Ctrl + P | Print QR           |
| Ctrl + F | Search History     |
| Delete   | Delete Selected QR |

---

# Flutter local persistence Schema

Storage Key:

```text id="qr-storage"
ph_qr
```

Structure:

```json id="qr-storage-json"
{
  "version": 1,
  "history": [],
  "favorites": [],
  "templates": [],
  "settings": {
    "defaultSize": 512,
    "defaultErrorCorrection": "M",
    "foregroundColor": "#000000",
    "backgroundColor": "#FFFFFF"
  }
}
```

---

# Error Handling

Recover gracefully from:

* Invalid input data
* Unsupported image formats
* Camera unavailable
* Failed exports
* Corrupted history

Display clear guidance and allow the user to retry where appropriate.

---

# Performance Targets

* Generate QR in under 100ms
* Update preview in real time
* Save history instantly
* Load history of 5,000+ entries without noticeable delay

---

# Accessibility

Support:

* Keyboard navigation
* Screen readers
* High contrast themes
* Reduced motion
* Adjustable preview zoom
* Accessible labels for all controls

---

# Acceptance Criteria

The QR Generator module is complete when:

* All supported QR types can be generated offline.
* Live preview updates instantly.
* Appearance customization works correctly.
* Logo insertion and error correction settings function reliably.
* QR history and favorites persist locally.
* Scanner supports both camera input (when available) and image upload.
* Export and print options work for individual and batch QR codes.
* Keyboard shortcuts and accessibility requirements are implemented.
* Performance targets are consistently achieved.
