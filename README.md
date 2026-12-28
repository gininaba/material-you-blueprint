<div align="center">

# Material You Blueprint

**A production-grade Material You (Material Design 3) Agent Skill for AI coding assistants.**  
*Jetpack Compose first · Portable JSON design tokens for Web & Flutter · Extracted from real-world M3 customization patterns*

[![License: MIT](https://img.shields.io/badge/License-MIT-8B418F?style=flat-square)](./LICENSE)
[![Material Design 3](https://img.shields.io/badge/Material_3-Material_You-A23F16?style=flat-square)](https://m3.material.io/)
[![Jetpack Compose](https://img.shields.io/badge/Android-Jetpack_Compose-006780?style=flat-square)](https://developer.android.com/compose)
[![Agent Skill](https://img.shields.io/badge/Standard-Agent_Skills-362F30?style=flat-square)](./skills/material-you-blueprint/SKILL.md)

[Quick Install](#quick-install) · [What's Different](#what-makes-this-different-from-stock-m3) · [Color & Type](#color--typography-snapshot) · [Adaptive Grid](#5-tier-adaptive-breakpoints) · [Pairing with `material-3`](#pairing-with-material-3) · [Prompts](#example-prompts)

</div>

---

## Why `material-you-blueprint`?

Most Material Design 3 skills teach the generic baseline spec. Real production apps customize M3 deliberately so brand personality, visual hierarchy, and contrast hold up on every screen size.

**`material-you-blueprint`** packages the concrete design-system customizations from Google's *Now in Android* case study into a lightweight, progressive-disclosure Agent Skill (`SKILL.md` + 4 focused reference guides + W3C-style JSON tokens) so your coding agent applies cohesive, tested Material You patterns right out of the box.

---

## Quick Install

### Universal Agent Skills CLI *(Recommended)*

Works with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and **Gemini CLI**:

```bash
npx skills add gininaba/material-you-blueprint
```

<details>
<summary><strong>Manual Install & Clean Uninstall</strong></summary>

#### Manual Install
Clone or copy `skills/material-you-blueprint/` into your agent's skills directory:
- **Antigravity (Global):** `~/.gemini/config/skills/material-you-blueprint/`
- **Project-Local (Single Repo):** `.agents/skills/material-you-blueprint/`

#### Uninstall Anytime
Skills are plain Markdown/JSON files with zero background services or scripts:
```bash
npx skills remove material-you-blueprint
```
Or simply delete the `material-you-blueprint/` folder from your skills directory.

</details>

---

## What Makes This Different from Stock M3?

| Area | Stock Material 3 Default | `material-you-blueprint` Override |
| :--- | :--- | :--- |
| **Primary / Outlined / Text Buttons** | Chromatic `primary` fill & text | Neutral high-contrast fills (`inverseSurface` / `onBackground`) so brand color stays reserved for active & selected states |
| **Active & Selected States** | Same tonal container in Light & Dark | **Light:** `primaryContainer` / `onPrimaryContainer` → **Dark:** shifts to `primary` / `onPrimary` for crisp legibility |
| **Screen Backdrops** | Flat `surface` everywhere | Dual-layer dynamic-themeable gradient backdrop on discovery feeds (*For You*, *Saved*); flat `surface` on lists, details, search & modals |
| **Neutral Surfaces** | Pure dynamic neutral | Altered neutral surfaces (`#FCFCFC` light / `#201A1B` dark) with `5%–14%` tonal elevation overlays |
| **Feed Cards** | `12dp` corner radius | Expressive **`24dp`** radius cards in 3 densities (`filled`, `compact`, `props-only`) floating cleanly on `background` |
| **Typography Weights** | Regular `titleLarge`, Medium labels | Bold-upgraded Roboto on `titleLarge`, `titleMedium`, `labelLarge`, `labelMedium`, and `labelSmall` |
| **Controls & Toggles** | `52×32dp` switch, plain icon buttons | Slimmer `48×24dp` pill switch + `40×40dp` circular follow/bookmark toggles (`48dp` minimum touch targets) |
| **Onboarding** | Often built as a blocking wizard | Non-blocking inline topic/author picker above a live preview feed |

---

## Color & Typography Snapshot

### Semantic Palette (Light & Dark)

| Role | Light | Dark | Key Usage |
| :--- | :---: | :---: | :--- |
| **Seed** | `#8C4190` | `#8C4190` | Theme Builder origin (with `#FF8456` secondary, `#B3E9FF` tertiary) |
| `primary` / `onPrimary` | `#8B418F` / `#FFFFFF` | `#FFA9FE` / `#560A5D` | Brand accents & Dark-mode active selection pills |
| `primaryContainer` / `onPrimaryContainer` | `#FFD6FA` / `#36003C` | `#702776` / `#FFD6FA` | Light-mode active pills, gradient backdrop layer |
| `secondary` / `secondaryContainer` | `#A23F16` / `#FFDBCF` | `#FFB59B` / `#812800` | Warm coral accent & gradient pair (`#FFA8FF` → `#FF8B5E`) |
| `tertiary` / `tertiaryContainer` | `#006780` / `#B8EAFF` | `#5DD5FC` / `#004D61` | Cool sky accent & gradient pair (`#5DD5FC` → `#FFA9FE`) |
| `surface` / `onSurface` | `#FCFCFC` / `#201A1B` | `#201A1B` / `#ECDFE0` | Altered high-clarity neutral canvas & primary ink |
| `surfaceVariant` / `onSurfaceVariant` | `#EDDEE8` / `#4D444C` | `#4D444C` / `#D0C3CC` | Unfollowed tags, secondary ink, tab dividers |
| `inverseSurface` / `inverseOnSurface` | `#362F30` / `#FAEEEF` | `#ECDFE0` / `#201A1B` | High-contrast neutral filled buttons & light backdrop base |

> Full tonal palettes, Android 12+ `dynamicLightColorScheme` setup, tonal elevation formulas, and Compose/CSS gradient implementations live in [color-and-theming.md](./skills/material-you-blueprint/references/color-and-theming.md).

### Highlighted Roboto Type Overrides

| Slot | Spec | Why It's Upgraded |
| :--- | :--- | :--- |
| `headlineSmall` | Regular `24/32` · `0sp` | Clean, airy feed card headlines |
| `titleLarge` | **Bold** `22/28` · `0sp` | High-clarity top app bars & section titles |
| `titleMedium` | **Bold** `16/24` · `+0.15sp` | Distinct author names & card subheaders |
| `labelLarge` | **Bold** `14/20` · `+0.10sp` | Crisp pill buttons, tabs, drawer items & dialog actions |
| `labelMedium` | **Bold** `12/16` · `+0.50sp` | Legible bottom nav & navigation rail labels |
| `labelSmall` | **Bold** `11/16` · `+0.50sp` | Scannable topic tags, chips & card metadata badges |

---

## 5-Tier Adaptive Breakpoints

| Tier | Width | Columns | Margin / Gutter | Navigation Chrome | Layout Pattern |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **Extra Small (Phone)** | `0–599dp` | 4 | `16dp` / `16dp` | Bottom Bar (`80dp`) | Single-column feed |
| **Small (Foldable)** | `600–904dp` | 8 | `32dp` / `16dp` | Navigation Rail (`80dp`) | 2-column grid |
| **Medium (Tablet)** | `905–1239dp` | 12 | `32dp` / `12dp` | Navigation Rail (`80dp`) | 2-col feed or List-Detail (`399dp` + `362dp`) |
| **Medium-Large** | `1240–1439dp` | 12 | `200dp` / `24dp` | Navigation Rail (`80dp`) | Centered multi-col / List-Detail |
| **Large (Desktop)** | `1440+dp` | 12 (`72dp`) | `28dp` / `24dp` | Permanent Drawer (`256dp`) | `1080dp` centered canvas + `460×560dp` modals |

---

## Pairing with `material-3`

> [!TIP]
> **`material-you-blueprint` pairs seamlessly with a general `material-3` skill.**  
> Built-in precedence rules in `SKILL.md` keep agents consistent automatically:
> - **`material-you-blueprint` owns** visual identity, altered neutrals, dual-layer gradient backdrops, neutral buttons, Light→Dark selection shifts, `24dp` feed cards, bold title/label weights, and 5-tier feed/List-Detail layouts.
> - **`material-3` owns** everything else — standard M3 components not customized here (text fields, bottom sheets, date/time pickers, snackbars, FABs, sliders), M3 Expressive spring motion physics, and broad accessibility rules.

---

## Example Prompts

Copy and adapt these directly in your AI coding assistant:

```text
Use material-you-blueprint to set up Theme.kt, Type.kt, and Shape.kt in Jetpack Compose
with Android 12+ Dynamic Color and the dual-layer gradient backdrop.
```

```text
Audit this Compose screen using material-you-blueprint: upgrade the feed cards to 24dp
with bookmark toggles and adapt navigation from BottomBar to NavigationRail on tablets
(keep our app's existing brand seed color).
```

```text
Convert material-you-blueprint's design-tokens.json into CSS custom properties and a
Tailwind v4 @theme block supporting light and dark modes.
```

---

## Repository Structure

Built for **progressive disclosure** — agents load only the compact `SKILL.md` entrypoint first and pull detailed references on demand:

```text
material-you-blueprint/
├── README.md
├── LICENSE
└── skills/
    └── material-you-blueprint/
        ├── SKILL.md                             # Concise rules, quick-start, pairing & checklist
        ├── references/
        │   ├── color-and-theming.md             # Semantic schemes, tonal overlays, Dynamic Color, gradients (Compose + CSS)
        │   ├── typography-and-shapes.md         # 15-slot Roboto scale, radii & spacing tokens
        │   ├── components.md                    # Custom M3 component specs & Compose templates
        │   └── adaptive-layouts.md              # 5-tier breakpoints, List-Detail, UX states & adaptive scaffold
        └── resources/
            └── design-tokens.json               # Portable W3C-style JSON tokens (Android, Web, Flutter)
```

---

## Attribution & License

- **Skill instructions, documentation, and templates:** Licensed under the [MIT License](./LICENSE).
- **Design system attribution:** Design tokens, component anatomy, typography overrides, and layout specifications are adapted into Agent Skill Markdown instructions, JSON design tokens, and Jetpack Compose templates from Google's [Now in Android Case Study](https://www.figma.com/community/file/1164313362327941158/now-in-android-case-study) (licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) and informed by the open-source [android/nowinandroid](https://github.com/android/nowinandroid) project ([Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)).
- *Disclaimer: This is an independent community skill and is not affiliated with, sponsored by, or endorsed by Google LLC.*
