---
name: "GeoLab — Cartographic Field Guide"
description: "An editorial, trustworthy geography learning system anchored in deep forest green, warm cream, and subtle topographic clarity."
---

# GeoLab — Cartographic Field Guide

## Overview

GeoLab is an Azerbaijani-language geography learning, map exploration, and quiz platform. The visual language balances scholarly authority with calm editorial breathing room: deep forest green headers and ink-crisp typography sit on warm off-white paper surfaces, accented by muted sand and restrained turquoise. Generous whitespace, medium-radius cards, subtle borders, and light cartographic contour accents keep focus on maps, topics, and questions without clutter.

## Colors

The palette preserves GeoLab's core brand colors verbatim and pairs them with warm paper tonal surfaces and high-contrast ink tones:

- **Deep Forest Green (`#1B3B2B`)**: Full-width header, footer, and primary brand anchor.
- **Warm Cream (`#F4F1E8`)**: Primary page ground, hero pill-button fill, and high-contrast text on deep forest green.
- **Dark Green Text (`#17382B`)**: Primary reading ink and pill-button label color.
- **Subtle Green Border (`#2F6A4F`)**: Card outlines, pill-button borders, and secondary interactive strokes.
- **Muted Sand (`#D9D2C0`) & Restrained Turquoise (`#267270`)**: Secondary accents for subtle tags, map-grid markers, and active indicators.

```yaml
colors:
  deep-forest-green: "#1B3B2B"
  warm-cream: "#F4F1E8"
  dark-green-text: "#17382B"
  subtle-green-border: "#2F6A4F"
  muted-sand: "#D9D2C0"
  restrained-turquoise: "#267270"
  primary: "#1B3B2B"
  on-primary: "#F4F1E8"
  primary-hover: "#17382B"
  secondary: "#2F6A4F"
  on-secondary: "#F4F1E8"
  tertiary: "#267270"
  on-tertiary: "#FFFFFF"
  surface: "#F4F1E8"
  on-surface: "#17382B"
  on-surface-variant: "#2D4D3C"
  surface-container-lowest: "#FEFCF8"
  surface-container-low: "#EFECE2"
  surface-container: "#E5E2DA"
  surface-container-high: "#DBD7CD"
  outline: "#2F6A4F"
  outline-variant: "#C9C6BE"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  success: "#1B5E3A"
  on-success: "#FFFFFF"
```

## Typography

A clean, readable sans-serif pairing with full Azerbaijani diacritic support (`ə`, `ğ`, `ı`, `ö`, `ş`, `ü`, `ç`): **Red Hat Display** brings geometric clarity to headlines and the GeoLab wordmark, **Commissioner** delivers high legibility for body copy and navigation, and **Reddit Mono** formats map scales (`Miqyas: 1:1 500 000`) and coordinates with `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Display"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Red Hat Display"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
  headline-md:
    fontFamily: "Red Hat Display"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
  headline-sm:
    fontFamily: "Red Hat Display"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
  title-lg:
    fontFamily: "Red Hat Display"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
  mono-sm:
    fontFamily: "Reddit Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
```

## Layout & Spacing

Desktop layouts use a wide 12-column grid (max-width `1200px`) with generous vertical rhythm and open whitespace. Mobile layouts (`390px`) collapse to a single-column flow with `16px` horizontal padding and comfortable `44px+` touch targets. An 8px base unit governs all component and section spacing.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
```

## Elevation & Depth

GeoLab relies on tonal surface stepping (`surface` → `surface-container-lowest` → `surface-container-low`) and crisp `1px` borders (`outline-variant` or `subtle-green-border`) rather than heavy drop shadows. Interactive cards use at most a restrained `shadow-sm` on hover; modals and drawers use a clean border and subtle shadow.

## Shapes

Cards and media frames use medium radii (`12px`–`16px`) for an approachable, editorial feel. All functional buttons use a consistent pill-shaped capsule form (`rounded-full`, `9999px`) with comfortable horizontal padding and `44px+` mobile tap height.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are calm and restrained, honouring `prefers-reduced-motion`. Interactive button states and carousel slides use gentle opacity and transform transitions without jarring movement.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Language**: All visible interface labels, navigation, headings, and content are strictly in **Azerbaijani**.
- **Accuracy & Placeholders**: Never invent facts, statistics, prices, biographies, awards, or map claims. Mark any unsupplied copy clearly as editable placeholder text (e.g., `[Redaktə edilə bilən mətn]`).
- **Navigation Labels**: Exact labels: `Haqqımızda`, `Öyrən`, `Xəritələr`, `Sınaqlar`, `Əlaqə`.
- **Contact Details**: Exact phone `+994 70 556 46 49` (`tel:+994705564649`) and email `qurbanovelmir084@gmail.com` (`mailto:qurbanovelmir084@gmail.com`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Carousel** → `@components/carousel.html` — `carousel-default`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

## Do's and Don'ts

- **Do**: Keep all three homepage hero buttons (`Öyrənməyə başla`, `Xəritələrə bax`, `Sınağa başla`) in the exact same pill style: `bg-warm-cream text-dark-green-text border border-subtle-green-border rounded-full`.
- **Do**: Use a full-width `#1B3B2B` (`bg-deep-forest-green`) header on every desktop and mobile screen with the GeoLab globe/contour mark and bold `GeoLab` wordmark.
- **Don't**: Invent statistics, ratings, prices, user counts, or login/payment flows.
- **Don't**: Use glowing orbs or abstract sci-fi spheres; use realistic Earth, Caucasus/Azerbaijan relief, and Azerbaijan nature imagery.
