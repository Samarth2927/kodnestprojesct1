# KodNest Premium Build System

A premium B2C design system. Calm, intentional, coherent, confident.

---

## Design Philosophy

- **Calm** — No gradients, glassmorphism, neon, or animation noise
- **Intentional** — Every decision serves the user
- **Coherent** — One visual language across all surfaces
- **Confident** — Large type, generous whitespace, no hype

---

## Color System (Maximum 4)

| Token | Hex | Use |
|-------|-----|-----|
| Background | `#F7F6F3` | Page, panels |
| Primary Text | `#111111` | Headings, body, borders |
| Accent | `#8B0000` | Primary buttons, links, emphasis |
| Success | `#4A6B4A` | Confirmation, success states |
| Warning | `#8B6F47` | Warnings, caution |

Additional semantic: `--color-text-muted` (`#5C5B57`), `--color-border` (`#E5E3DF`).

---

## Typography

- **Headings**: Cormorant Garamond (serif), large, confident, generous spacing
- **Body**: IBM Plex Sans (sans-serif), 16–18px, line-height 1.6–1.8
- **Text blocks**: Max width 720px
- No decorative fonts, no random sizes

---

## Spacing Scale (8px Only)

| Token | Value | Use |
|-------|-------|-----|
| `--space-xs` | 8px | Tight padding, icon gaps |
| `--space-sm` | 16px | Standard padding |
| `--space-md` | 24px | Section gaps |
| `--space-lg` | 40px | Header, section padding |
| `--space-xl` | 64px | Major section breaks |

**Never use** 13px, 27px, or any non-scale value. Whitespace is part of the design.

---

## Global Layout Structure

Every page follows this structure:

```
[Top Bar]
    ↓
[Context Header]
    ↓
[Primary Workspace (70%) | Secondary Panel (30%)]
    ↓
[Proof Footer]
```

### Top Bar
- **Left**: Project name (serif)
- **Center**: Progress (Step X / Y)
- **Right**: Status badge (Not Started / In Progress / Shipped)

### Context Header
- Large serif headline
- One-line subtext
- Clear purpose, no hype

### Primary Workspace
- Main interaction area
- Clean cards, predictable components
- No crowding

### Secondary Panel
- Short step explanation
- Copyable prompt box
- Buttons: Copy, Build in Lovable, It Worked, Error, Add Screenshot
- Calm styling

### Proof Footer
- Checklist: □ UI Built □ Logic Working □ Test Passed □ Deployed
- Each checkbox requires user proof input
- Persistent bottom section

---

## Components

### Buttons
- **Primary**: Solid deep red (`#8B0000`), white text
- **Secondary**: Outlined, transparent
- **Ghost**: Transparent, subtle hover
- Same hover effect and border radius (4px) everywhere

### Inputs
- Clean borders
- No heavy shadows
- Clear focus state (2px outline)

### Cards
- Subtle border
- No drop shadows
- Balanced padding (24px)

### Badges
- Uppercase, letter-spacing
- Not Started / In Progress / Shipped

---

## Interaction Rules

- Transitions: 150–200ms, ease-in-out
- No bounce, no parallax

---

## Error & Empty States

### Errors
- Explain what went wrong
- Explain how to fix
- Never blame the user

### Empty States
- Provide next action
- Never feel dead

---

## File Structure

```
design-system/
├── index.css      # Bundle (import all)
├── tokens.css     # Colors, typography, spacing
├── base.css       # Reset, typography base
├── components.css # Buttons, inputs, cards, badges
├── layout.css     # Top bar, header, workspace, footer
└── states.css     # Error, empty states
```

---

## Usage

```html
<link rel="stylesheet" href="design-system/index.css" />
```

Or in build tools, import `design-system/index.css`.
