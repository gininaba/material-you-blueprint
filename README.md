# Material You Blueprint (`material-you-blueprint`)

A production-grade **Material You (Material Design 3)** Agent Skill extracted
from Google's *Now in Android* Figma case study — built **Jetpack Compose first**
with portable W3C-style JSON design tokens for Web, Flutter, and cross-platform
teams.

## Why This Skill Exists

Generic Material 3 guides explain the baseline spec, but real apps customize M3
intentionally. `material-you-blueprint` teaches AI coding agents the exact
production customizations that elevate a Material You interface:

- **Altered Neutral Surfaces + Dynamic Color:** Seeded from `#8C4190` (plum),
  `#FF8456` (coral), and `#B3E9FF` (sky) with customized neutral surfaces
  (`#FCFCFC` light / `#201A1B` dark) and tonal elevation overlays (`5%–14%`).
- **Dynamic-Themeable Dual-Layer Gradient Backdrops:** Subtle 50%-opacity
  gradient backdrop applied selectively to discovery/feed screens, while keeping
  lists, details, search, and modals on flat `surface`.
- **Intentional Light/Dark Selection Shifts:** High-contrast neutral primary
  buttons (`inverseSurface` / `onBackground`) keep chromatic accents reserved
  for active states (`primaryContainer` in Light → `primary` in Dark).
- **Bold-Upgraded Roboto Type Scale:** All 15 M3 slots with deliberate Bold
  upgrades on `titleLarge`, `titleMedium`, `labelLarge`, `labelMedium`, and
  `labelSmall`.
- **Custom M3 Components & 5-Tier Adaptive Layouts:** Exact specs and Compose
  templates for 3-density `24dp` stacked feed cards, `40dp` circular bookmark/follow
  toggles, topic tags/chips/list items, slimmer `48×24dp` switches, `28dp` modal
  dialogs, `0–1440+dp` grids, List-Detail panes, and non-blocking inline onboarding.
- **Pairs Cleanly with `material-3`:** Includes explicit precedence rules so
  agents use `material-you-blueprint` for custom visual identity, buttons,
  cards, gradients, and selection tokens while delegating motion physics and
  standard M3 components (text fields, bottom sheets, pickers, snackbars, FABs)
  to a general `material-3` skill.

---

## Installation

### Option 1: Universal Agent Skills CLI (Recommended)

Works across Antigravity, Claude Code, Cursor, Codex, and Gemini CLI:

```bash
npx skills add gininaba/material-you-blueprint
```

### Option 2: Manual Install (Antigravity / Project-Local)

Copy `skills/material-you-blueprint` into either:
- **Global skills directory:** `~/.gemini/config/skills/material-you-blueprint/`
- **Project-local skills directory:** `.agents/skills/material-you-blueprint/`

---

## Repository Structure

```text
material-you-blueprint/
├── README.md
├── LICENSE
└── skills/
    └── material-you-blueprint/
        ├── SKILL.md                             # Main skill instructions & checklist
        ├── references/
        │   ├── color-and-theming.md             # Palettes, tonal overlays, Dynamic Color & gradient backdrops
        │   ├── typography-and-shapes.md         # 15-slot Roboto scale, radii & spacing primitives
        │   ├── components.md                    # Custom M3 component specs & Compose templates
        │   └── adaptive-layouts.md              # 5-tier breakpoints, List-Detail & UX states
        └── resources/
            └── design-tokens.json               # Portable JSON tokens (Android, Web/CSS, Flutter)
```

---

## Example Prompts

Once installed, try prompts like:
- *"Build a Jetpack Compose feed screen using `material-you-blueprint` with the dual-layer gradient backdrop, 24dp stacked cards, and adaptive NavigationRail on tablets."*
- *"Set up `Theme.kt`, `Type.kt`, and `Shape.kt` following `material-you-blueprint` with Android 12+ Dynamic Color fallback."*
- *"Export `material-you-blueprint` design tokens into CSS custom properties and Tailwind config for our web dashboard."*

---

## Attribution & License

- Skill instructions, documentation, and templates in this repository are
  licensed under the **MIT License** (see [LICENSE](./LICENSE)).
- Design system specifications, color guidance, and layout patterns are adapted
  into Agent Skill guidance, JSON tokens, and Compose templates from Google's
  [Now in Android Case Study](https://www.figma.com/community/file/1164313362327941158/now-in-android-case-study)
  (licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) and
  informed by the open-source
  [android/nowinandroid](https://github.com/android/nowinandroid) project
  ([Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)). This project is
  an independent community skill and is not affiliated with or endorsed by
  Google.
