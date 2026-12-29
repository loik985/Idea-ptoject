---
name: "NextMove"
description: "Crisp editorial light-mode design system for a neighborhood tabletop and board game player-finder."
---

## Overview

NextMove connects local board game, chess, and tabletop players for casual evening or weekend sessions at neighborhood cafes, parks, and game shops. The interface feels like a well-kept community bulletin board meets a modern editorial directory: approachable, legible at a glance, and grounded in tactile surfaces without visual clutter or neon gaming clichés.

- **Brand Personality:** Warm, neighborly, organized, and unhurried.
- **Design Style:** Crisp Editorial — flat tonal layering (`surface` to `surface-container-low`), 1px hairline borders (`outline-variant`), zero drop shadows, and tight functional typography.

## Colors

The palette pairs a deep court-and-felt green (`primary`) with a warm clay-terracotta accent (`secondary`) on a soft off-white canvas (`surface`). Color never works alone: availability states and game categories always pair color with clear labels or icons.

- **Primary (`#004B28` / `#15653A`):** Used for primary CTAs ("Invite to Play", "Free Now" active state), active navigation indicators, and verified host badges.
- **Secondary (`#AA3700` / `#E85D26`):** Used sparingly for high-priority live availability ("Free Tonight"), open seat alerts, and map pin highlights.
- **Surfaces (`#F8FAF8` to `#FFFFFF`):** Flat tonal steps separate the main directory canvas (`surface`), filter bars (`surface-container-low`), and player cards (`surface-container-lowest`).

```yaml
colors:
  primary: "#004B28"
  on-primary: "#FFFFFF"
  primary-container: "#15653A"
  on-primary-container: "#FFFFFF"
  primary-soft: "#E9F4E8"
  on-primary-soft: "#00391C"
  secondary: "#AA3700"
  on-secondary: "#FFFFFF"
  secondary-container: "#E85D26"
  on-secondary-container: "#232323"
  secondary-soft: "#FFEDE8"
  on-secondary-soft: "#5C1A00"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000A"
  background: "#F8FAF8"
  on-background: "#191C1B"
  surface: "#F8FAF8"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F2F4F2"
  surface-container: "#ECEEEC"
  surface-container-high: "#E6E9E7"
  surface-container-highest: "#E1E3E1"
  on-surface: "#191C1B"
  surface-variant: "#DBE5DA"
  on-surface-variant: "#404941"
  outline: "#707A70"
  outline-variant: "#BFC9BE"
  inverse-surface: "#2E3130"
  inverse-on-surface: "#EFF1EF"
  haikyu-primary: "#C2410C"
  on-haikyu-primary: "#FFFFFF"
  haikyu-dark: "#181A1F"
  on-haikyu-dark: "#FFFFFF"
  haikyu-soft: "#FFF4ED"
  on-haikyu-soft: "#7C2D12"
  bluelock-primary: "#0B3B9E"
  on-bluelock-primary: "#FFFFFF"
  bluelock-dark: "#071330"
  on-bluelock-dark: "#E0F2FE"
  bluelock-soft: "#E8F1FF"
  on-bluelock-soft: "#0B2559"
  kuroko-primary: "#0369A1"
  on-kuroko-primary: "#FFFFFF"
  kuroko-accent: "#B91C1C"
  on-kuroko-accent: "#FFFFFF"
  kuroko-soft: "#EBF7FF"
  on-kuroko-soft: "#0C4A6E"
```

## Typography

A compact, functional three-font pairing: **Space Grotesk** gives headings and player names crisp geometric character, **Public Sans** keeps bios and venue notes effortless to scan, and **JetBrains Mono** anchors availability windows, distances, and ELO/skill ratings in `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.15px
  title-sm:
    fontFamily: "Space Grotesk"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Public Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Public Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Public Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Public Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Public Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop uses a sticky top navigation and filter bar above a **Split Map & List** layout (max-width 1440px, 60% scrollable player directory on the left, 40% sticky neighborhood venue map & selected-player preview on the right). Mobile collapses into a single-column fluid stack with a sticky activity filter strip and a quick List/Map toggle pill, keeping player cards airy and scannable on an 8px spacing grid (4px half-step for micro-alignments).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 20px
```

## Elevation & Depth

Flat tonal layering with crisp 1px borders (`outline-variant`). No drop shadows on cards or buttons; hierarchy comes from surface contrast (`surface` canvas behind `surface-container-lowest` `#FFFFFF` cards) and subtle border-color shifts on hover (`outline-variant` to `outline`). Sticky headers and modals use solid backgrounds without backdrop blur.

## Shapes

Crisp Editorial geometry: `8px` radius on player cards and map panels, `6px` on primary buttons and inputs, `4px` on game skill tags, and `9999px` pill radius reserved strictly for filter chips and live availability status badges.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Interactive feedback is immediate and understated. Filter chips, availability toggles, and card hover borders respond in 120ms; detail drawers and invite sheets enter with a crisp deceleration curve. Nothing loops or bounces.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Friendly, concrete, and neighborly. Sound like a real local player ("Up for 2–3 games of rapid chess at Bean & Board around 7 PM"), never corporate or hype-driven.
- **Capitalisation:** Sentence case for headings, buttons, and filter labels; Title Case for proper game titles (Chess, Catan, Wingspan, Azul, Go).
- **Button Labels:** Action-verb phrases ("Invite to Play", "Share Availability", "View Profile"). Never "Submit" or "OK".
- **Numbers & Times:** Use concise relative or window times (`Today 7–9 PM`, `0.6 mi`, `ELO 1420`) in `JetBrains Mono` with `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Avatar** → `@components/avatar.html` — `avatar-image`, `avatar-editable`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
