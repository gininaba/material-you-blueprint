---
name: material-you-blueprint
description: >-
  Production-grade Material You (Material Design 3) blueprint derived from the
  Now in Android case study: custom color schemes with altered neutral surfaces,
  dynamic-themeable dual-layer gradient backgrounds, bold-upgraded Roboto
  typography, custom M3 component overrides, and 5-tier adaptive layouts across
  phone, foldable, tablet, and desktop. Android Jetpack Compose first, with
  reusable W3C-style JSON design tokens for Web, Flutter, and cross-platform
  apps. Use when designing or building Material You / M3 screens, theming an
  Android Compose app beyond stock M3 defaults, implementing adaptive navigation
  and feed/list-detail layouts, or exporting Material You tokens.
---

# Material You Blueprint

A concrete, production-tested Material Design 3 (Material You) design system
extracted from Google's *Now in Android* case study. Rather than restating
generic Material 3 basics, this skill codifies the **specific intentional
customizations** that make a real Material You app feel expressive, legible,
and adaptive across form factors.

## Core Design Principles

1. **Customize Neutrals Intentionally, Test Contrast Strictly**: Start from a
   Material Theme Builder seed (`#8C4190` purple, `#FF8456` coral secondary,
   `#B3E9FF` sky tertiary), then refine the Neutral palette (`#FCFCFC` light
   surface / `#201A1B` dark surface) when brand clarity calls for cleaner
   surfaces. Any override beyond M3 dynamic generation **must** pass WCAG AA
   contrast checks (4.5:1 normal text, 3:1 large text/UI icons).
2. **Reserve Brand Accent for Active & Selected States**: Use high-contrast
   neutral fills (`inverseSurface` / `onBackground`) for standard filled,
   outlined, and text buttons so chromatic accents (`primary`, `primaryContainer`)
   clearly signal selection, active navigation, followed topics, and bookmarks.
3. **Shift Selection Tokens Between Light and Dark Mode**:
   - **Light mode** active pills, nav indicators, followed tags, and filled icon
     toggles use `primaryContainer` (`#FFD6FA`) with `onPrimaryContainer` (`#36003C`).
   - **Dark mode** active pills and indicators elevate to `primary` (`#FFA9FE`)
     with `onPrimary` (`#560A5D`) for crisp legibility against dark surfaces (`#201A1B`).
4. **Use Dual-Layer Gradient Backdrops Selectively**: Apply the subtle
   dynamic-themeable gradient backdrop (`inverseOnSurface` fading into
   `primaryContainer` at 50% overlay opacity) only on top-level discovery and
   curated feed screens (*For You*, *Saved*). Keep dense directory, detail,
   search, and modal settings screens on flat `surface`.
5. **Upgrade Structural Typography Weights**: Keep Roboto across all 15 M3 type
   slots, but upgrade `titleLarge`, `titleMedium`, `labelLarge`, `labelMedium`,
   and `labelSmall` to **Bold** so card titles, metadata, and dense mobile tags
   scan cleanly without inflating font sizes.
6. **Adapt Chrome and Grid Across 5 Breakpoints**: Transition smoothly from
   `NavigationBar` (`0–599dp`, 4 columns) → `NavigationRail` (`600–1439dp`,
   8–12 columns with List-Detail panes at `905+dp`) → permanent
   `NavigationDrawer` (`1440+dp`, 12 columns + `256dp` drawer).

---

## Reference Map (Load Only What You Need)

| Topic | File | When to Read |
| :--- | :--- | :--- |
| **Colors, Neutrals, Elevation & Gradients** | [references/color-and-theming.md](./references/color-and-theming.md) | Setting up `ColorScheme`, Dynamic Color (`dynamicLightColorScheme`), surface tint overlays, or the dual-layer gradient backdrop. |
| **Typography & Shape Tokens** | [references/typography-and-shapes.md](./references/typography-and-shapes.md) | Configuring the 15-slot Roboto scale, bold overrides, corner radii (`4dp`/`16dp`/`24dp`/`28dp`/`100dp`), or CSS/Flutter scales. |
| **Custom M3 Components** | [references/components.md](./references/components.md) | Building buttons, bookmark/follow icon toggles, 3-density stacked cards, topic tags/chips/list items, nav chrome, switches, tabs, or dialogs. |
| **Adaptive Layouts & States** | [references/adaptive-layouts.md](./references/adaptive-layouts.md) | Implementing the 5-tier breakpoint grid, phone/tablet/desktop navigation switching, List-Detail panes, inline onboarding, empty, loading, and offline states. |
| **Portable Design Tokens** | [resources/design-tokens.json](./resources/design-tokens.json) | Generating Tailwind/CSS custom properties, Flutter `ThemeData`, Style Dictionary outputs, or programmatic token audits. |

---

## Quick-Start Workflow (Jetpack Compose)

When applying this blueprint to an Android Jetpack Compose app:

1. **Theme & Dynamic Color (`Theme.kt`)**
   - Define `LightDefaultColorScheme` and `DarkDefaultColorScheme` using the exact
     hex values in [references/color-and-theming.md](./references/color-and-theming.md).
   - Provide a `LocalBackgroundTheme` and `LocalGradientColors` `CompositionLocal`
     so screens opt into flat `surface` vs. gradient backgrounds cleanly.
   - Support Android 12+ (`Build.VERSION_CODES.S`) dynamic wallpaper theming via
     `dynamicLightColorScheme(context)` / `dynamicDarkColorScheme(context)` with
     an optional high-contrast fallback and user preference toggle.
2. **Typography & Shapes (`Type.kt`, `Shape.kt`)**
   - Apply the 15-slot Roboto scale from
     [references/typography-and-shapes.md](./references/typography-and-shapes.md)
     (notably Bold `titleLarge`, `titleMedium`, and `label*` slots).
   - Use `RoundedCornerShape(24.dp)` for feed cards and topic list items,
     `RoundedCornerShape(28.dp)` for dialogs, `CircleShape` (`100.dp`) for
     buttons, nav pills, and icon toggles.
3. **Custom Component Layer (`designsystem/component/`)**
   - Wrap Material 3 primitives (`Button`, `OutlinedButton`, `TextButton`,
     `IconToggleButton`, `Card`, `NavigationBar`, `NavigationRail`,
     `NavigationDrawerItem`, `FilterChip`, `TabRow`, `AlertDialog`) so custom
     button neutrality, `24.dp` card geometry, and dark-mode selection shifts
     are enforced in one place — see [references/components.md](./references/components.md).
4. **Adaptive Scaffold & States**
   - Drive navigation chrome and column count from `WindowSizeClass` (or exact
     breakpoint tiers in [references/adaptive-layouts.md](./references/adaptive-layouts.md)).
   - Never block first launch with a full-screen onboarding gate; render inline
     interest selection above a live preview feed.

---

## Cross-Platform Usage (Web / Flutter / Tokens)

For non-Android projects, consume [resources/design-tokens.json](./resources/design-tokens.json)
directly:
- Map `color.sys.light.*` and `color.sys.dark.*` to CSS variables (`--md-sys-color-*`)
  or Flutter `ColorScheme`.
- Replicate the gradient backdrop using two stacked linear gradients over the
  surface base (`0% → 72%` top fade and `26% → 100%` bottom fade at `0.5` alpha).
- Preserve the same responsive breakpoints (`600px`, `905px`, `1240px`, `1440px`)
  and `24px` card / `28px` dialog / pill button shape hierarchy.

---

## Pairing with Generic `material-3` Skills

`material-you-blueprint` is designed to layer cleanly on top of a general
Material Design 3 skill (such as `material-3`). When both skills are active:

- **`material-you-blueprint` takes precedence** for visual identity and
  intentional overrides: altered neutral surfaces, dual-layer gradient
  backdrops, neutral high-contrast buttons (`inverseSurface` / `onBackground`),
  Light (`primaryContainer`) → Dark (`primary`) selection token shifts, `24dp`
  feed cards, bold `titleLarge`/`titleMedium`/`label*` typography weights, and
  5-tier adaptive feed/List-Detail layouts.
- **`material-3` takes precedence** for everything outside this blueprint:
  general M3 components not customized here (text fields, bottom sheets, date
  and time pickers, snackbars, FABs, sliders), M3 Expressive spring motion
  physics, newer `surfaceContainer*` elevation roles, and broad accessibility
  guidance.

---

## Verification Checklist & Anti-Patterns

Before considering a screen complete, verify:
- [ ] **No hardcoded hex colors in UI composables/views** — every fill, stroke,
  and text color resolves through semantic theme tokens.
- [ ] **Dark mode selection contrast verified** — active nav indicators, topic
  tags, and toggles switch cleanly from `primaryContainer` (light) to `primary`
  (dark) with matching `onPrimary*` ink.
- [ ] **Gradient discipline respected** — gradient backdrop appears on discovery
  feeds, not on dense lists, detail views, search results, or dialogs.
- [ ] **48dp minimum touch targets** — even when visual controls are `32dp`
  (`TopicTag`, `TopicChip`), `40dp` (`Button`, `IconToggleButton`), or `24dp`
  (`Switch`, `RadioButton`, `Checkbox`), interactive hit areas remain at least
  `48dp × 48dp`.
- [ ] **No stock-M3 button color clashing** — primary CTA buttons use high-contrast
  `inverseSurface` / `onBackground` styling rather than competing visually with
  selected topic chips and cards.
- [ ] **Edge-to-edge & adaptive safety** — tested in both Light and Dark themes
  across Compact (`412dp`), Medium/Tablet (`905dp`), and Large (`1440dp`) widths
  without clipped labels or single-column stretched cards on wide viewports.
