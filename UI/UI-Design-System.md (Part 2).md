# 12-UI-Design-System.md (Part 2)

# Color System

## Overview

The color system is designed around dynamic theming with semantic color tokens. Every component should reference design tokens rather than hardcoded color values, allowing instant theme switching without visual inconsistencies.

All themes support:

* Light Mode
* Dark Mode
* High Contrast Mode
* Glass Surfaces
* Dynamic Accent Colors

---

# Color Philosophy

Every theme contains five primary color groups:

* Primary
* Secondary
* Accent
* Neutral
* Semantic

Applications should **never** reference raw HEX values inside components.

Always use theme tokens.

---

# Theme Token Architecture

```text id="theme-tokens"
Primary
│
├── 50
├──100
├──200
├──300
├──400
├──500
├──600
├──700
├──800
└──900
```

Every theme follows the same scale.

---

# Universal Semantic Colors

| Token    | Light   | Dark    | Purpose     |
| -------- | ------- | ------- | ----------- |
| Success  | #22C55E | #4ADE80 | Completed   |
| Warning  | #F59E0B | #FBBF24 | Attention   |
| Error    | #EF4444 | #F87171 | Errors      |
| Info     | #3B82F6 | #60A5FA | Information |
| Disabled | #CBD5E1 | #475569 | Disabled UI |

---

# Background Tokens

| Token                | Light                  | Dark                |
| -------------------- | ---------------------- | ------------------- |
| Background Primary   | #F8FAFC                | #09090B             |
| Background Secondary | #FFFFFF                | #18181B             |
| Background Tertiary  | #F1F5F9                | #27272A             |
| Sidebar              | #FFFFFF                | #111827             |
| Card                 | rgba(255,255,255,0.72) | rgba(24,24,27,0.72) |
| Dialog               | rgba(255,255,255,0.86) | rgba(39,39,42,0.86) |

---

# Text Tokens

| Token     | Light   | Dark    |
| --------- | ------- | ------- |
| Primary   | #0F172A | #FAFAFA |
| Secondary | #475569 | #D4D4D8 |
| Muted     | #64748B | #A1A1AA |
| Disabled  | #94A3B8 | #71717A |
| Inverse   | #FFFFFF | #09090B |

---

# Border Tokens

| Token    | Light               | Dark                   |
| -------- | ------------------- | ---------------------- |
| Soft     | rgba(15,23,42,0.08) | rgba(255,255,255,0.08) |
| Standard | rgba(15,23,42,0.12) | rgba(255,255,255,0.12) |
| Strong   | rgba(15,23,42,0.18) | rgba(255,255,255,0.18) |

---

# Theme 1 — Ocean Blue

Primary

```text id="theme-ocean"
#2563EB
```

Accent

```text id="theme-ocean-accent"
#60A5FA
```

Gradient

```text id="theme-ocean-gradient"
#2563EB → #38BDF8
```

---

# Theme 2 — Emerald Forest

Primary

```text id="theme-emerald"
#059669
```

Accent

```text id="theme-emerald-accent"
#34D399
```

Gradient

```text id="theme-emerald-gradient"
#059669 → #10B981
```

---

# Theme 3 — Sunset Orange

Primary

```text id="theme-orange"
#EA580C
```

Accent

```text id="theme-orange-accent"
#FB923C
```

Gradient

```text id="theme-orange-gradient"
#EA580C → #FDBA74
```

---

# Theme 4 — Crimson Red

Primary

```text id="theme-red"
#DC2626
```

Accent

```text id="theme-red-accent"
#F87171
```

Gradient

```text id="theme-red-gradient"
#DC2626 → #FB7185
```

---

# Theme 5 — Royal Purple

Primary

```text id="theme-purple"
#7C3AED
```

Accent

```text id="theme-purple-accent"
#A78BFA
```

Gradient

```text id="theme-purple-gradient"
#7C3AED → #C084FC
```

---

# Theme 6 — Midnight Indigo

Primary

```text id="theme-indigo"
#4338CA
```

Accent

```text id="theme-indigo-accent"
#818CF8
```

Gradient

```text id="theme-indigo-gradient"
#4338CA → #6366F1
```

---

# Theme 7 — Arctic Cyan

Primary

```text id="theme-cyan"
#0891B2
```

Accent

```text id="theme-cyan-accent"
#67E8F9
```

---

# Theme 8 — Rose Blossom

Primary

```text id="theme-rose"
#E11D48
```

Accent

```text id="theme-rose-accent"
#FDA4AF
```

---

# Theme 9 — Lavender Mist

Primary

```text id="theme-lavender"
#8B5CF6
```

Accent

```text id="theme-lavender-accent"
#C4B5FD
```

---

# Theme 10 — Golden Amber

Primary

```text id="theme-gold"
#D97706
```

Accent

```text id="theme-gold-accent"
#FBBF24
```

---

# Theme 11 — Mint Green

Primary

```text id="theme-mint"
#10B981
```

Accent

```text id="theme-mint-accent"
#6EE7B7
```

---

# Theme 12 — Slate Gray

Primary

```text id="theme-slate"
#475569
```

Accent

```text id="theme-slate-accent"
#94A3B8
```

---

# Theme 13 — Carbon Black

Primary

```text id="theme-carbon"
#18181B
```

Accent

```text id="theme-carbon-accent"
#52525B
```

---

# Theme 14 — Coral Reef

Primary

```text id="theme-coral"
#F97316
```

Accent

```text id="theme-coral-accent"
#FDBA74
```

---

# Theme 15 — Sapphire

Primary

```text id="theme-sapphire"
#1D4ED8
```

Accent

```text id="theme-sapphire-accent"
#93C5FD
```

---

# Theme 16 — Ruby Wine

Primary

```text id="theme-ruby"
#BE123C
```

Accent

```text id="theme-ruby-accent"
#FB7185
```

---

# Theme 17 — Sky Blue

Primary

```text id="theme-sky"
#0EA5E9
```

Accent

```text id="theme-sky-accent"
#7DD3FC
```

---

# Theme 18 — Neon Lime

Primary

```text id="theme-lime"
#65A30D
```

Accent

```text id="theme-lime-accent"
#BEF264
```

---

# Theme 19 — Chocolate Brown

Primary

```text id="theme-brown"
#92400E
```

Accent

```text id="theme-brown-accent"
#D6A46B
```

---

# Theme 20 — Pearl White

Primary

```text id="theme-pearl"
#F8FAFC
```

Accent

```text id="theme-pearl-accent"
#CBD5E1
```

---

# Typography System

## Primary Font

```text id="primary-font"
Inter
```

---

## Monospace Font

```text id="mono-font"
JetBrains Mono
```

Used for:

* Markdown
* Code Blocks
* Terminal-style content

---

# Typography Scale

| Style      | Size | Weight |
| ---------- | ---: | -----: |
| Display XL | 48px |    700 |
| Display L  | 40px |    700 |
| H1         | 36px |    700 |
| H2         | 30px |    700 |
| H3         | 24px |    600 |
| H4         | 20px |    600 |
| H5         | 18px |    600 |
| Body Large | 18px |    400 |
| Body       | 16px |    400 |
| Body Small | 14px |    400 |
| Caption    | 12px |    400 |

Line height should be approximately **1.5×** the font size for body text.

---

# Gradient Library

Reusable gradients include:

* Ocean Blue
* Emerald Green
* Sunset Orange
* Royal Purple
* Crimson Red
* Sky Blue
* Arctic Cyan
* Midnight Indigo
* Golden Amber
* Rose Blossom

Gradients are used for:

* Splash screen
* Onboarding
* Hero cards
* Progress bars
* Charts
* Accent backgrounds

---

# Shadow Tokens

| Token     | Usage           |
| --------- | --------------- |
| Shadow XS | Small buttons   |
| Shadow SM | Inputs          |
| Shadow MD | Cards           |
| Shadow LG | Dialogs         |
| Shadow XL | Floating panels |

Shadows should use soft opacity and large blur radii to reinforce the glass aesthetic.

---

# Dynamic Theme Switching

Requirements:

* No page reload
* Preserve scroll position
* Preserve editor state
* Transition colors smoothly
* Update all design tokens simultaneously

Maximum transition duration:

**100ms**

---

# High Contrast Mode

High Contrast Mode should:

* Increase text contrast
* Reduce transparency
* Strengthen borders
* Increase focus ring visibility
* Replace subtle shadows with solid outlines where necessary

---

# Acceptance Criteria

The color and typography system is complete when:

* All UI elements consume semantic design tokens.
* Twenty built-in themes are available.
* Light, Dark, and High Contrast modes render correctly.
* Typography follows a consistent scale.
* Theme switching is immediate and visually seamless.
* Components remain accessible across all themes.
