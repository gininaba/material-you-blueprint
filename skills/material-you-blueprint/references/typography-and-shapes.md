# Typography, Shapes & Spacing Scale

Exact typographic and geometric tokens extracted from the Figma `Styles` and
`Components` pages.

---

## 1. Roboto 15-Slot Type Scale

Uses Google's open-source **Roboto** family across all 15 Material 3 roles, with
deliberate **Bold weight upgrades** on `titleLarge`, `titleMedium`, `labelLarge`,
`labelMedium`, and `labelSmall` compared to stock M3 defaults.

| M3 Slot | Weight | Size | Line Height | Tracking (Letter Spacing) | Custom vs. Stock M3 | Primary Usage |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| `displayLarge` | Regular (400) | `57sp` | `64sp` | `-0.25sp` | Stock | Hero marketing / splash display |
| `displayMedium` | Regular (400) | `45sp` | `52sp` | `0sp` | Stock | Feature showcase banners |
| `displaySmall` | Regular (400) | `36sp` | `44sp` | `0sp` | Stock | Large screen section headers |
| `headlineLarge` | Regular (400) | `32sp` | `40sp` | `0sp` | Stock | Detail page titles |
| `headlineMedium` | Regular (400) | `28sp` | `36sp` | `0sp` | Stock | Onboarding prompts, modal titles |
| `headlineSmall` | Regular (400) | `24sp` | `32sp` | `0sp` | Stock | **Feed card headlines** (`stacked-card`) |
| `titleLarge` | **Bold (700)** | `22sp` | `28sp` | `0sp` | **Upgraded to Bold** | Top app bar title, major list headers |
| `titleMedium` | **Bold (700)** | `16sp` | `24sp` | `+0.15sp` | **Upgraded to Bold** | Card subheaders, author names, dialog subtitles *(note: Figma spec slide notes 18sp; actual text style token is 16sp Bold)* |
| `titleSmall` | Medium (500) | `14sp` | `20sp` | `+0.10sp` | Stock | Compact list titles, featured links |
| `bodyLarge` | Regular (400) | `16sp` | `24sp` | `+0.50sp` | Stock | **Feed card body copy**, descriptions |
| `bodyMedium` | Regular (400) | `14sp` | `20sp` | `+0.25sp` | Stock | Dialog body text, secondary copy |
| `bodySmall` | Regular (400) | `12sp` | `16sp` | `+0.40sp` | Stock | Timestamps, URLs, helper captions |
| `labelLarge` | **Bold (700)** | `14sp` | `20sp` | `+0.10sp` | **Upgraded to Bold** | **Buttons, tabs, drawer nav items, dialog actions** |
| `labelMedium` | **Bold (700)** | `12sp` | `16sp` | `+0.50sp` | **Upgraded to Bold** | **Bottom nav & navigation rail labels** |
| `labelSmall` | **Bold (700)** | `11sp` | `16sp` | `+0.50sp` | **Upgraded to Bold** | **Topic tags, topic chips, card metadata badges** |

---

## 2. Jetpack Compose `Typography`

```kotlin
import androidx.compose.material3.Typography
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.LineHeightStyle
import androidx.compose.ui.text.style.LineHeightStyle.Alignment
import androidx.compose.ui.text.style.LineHeightStyle.Trim
import androidx.compose.ui.unit.sp

private val DefaultLineHeightStyle = LineHeightStyle(
    alignment = Alignment.Center,
    trim = Trim.None,
)

val BlueprintTypography = Typography(
    displayLarge = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Normal,
        fontSize = 57.sp,
        lineHeight = 64.sp,
        letterSpacing = (-0.25).sp,
    ),
    displayMedium = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Normal,
        fontSize = 45.sp,
        lineHeight = 52.sp,
        letterSpacing = 0.sp,
    ),
    displaySmall = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Normal,
        fontSize = 36.sp,
        lineHeight = 44.sp,
        letterSpacing = 0.sp,
    ),
    headlineLarge = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Normal,
        fontSize = 32.sp,
        lineHeight = 40.sp,
        letterSpacing = 0.sp,
    ),
    headlineMedium = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Normal,
        fontSize = 28.sp,
        lineHeight = 36.sp,
        letterSpacing = 0.sp,
    ),
    headlineSmall = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Normal,
        fontSize = 24.sp,
        lineHeight = 32.sp,
        letterSpacing = 0.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
    titleLarge = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Bold,
        fontSize = 22.sp,
        lineHeight = 28.sp,
        letterSpacing = 0.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
    titleMedium = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Bold,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.15.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
    titleSmall = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Medium,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.1.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
    bodyLarge = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.5.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
    bodyMedium = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Normal,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.25.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
    bodySmall = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Normal,
        fontSize = 12.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.4.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
    labelLarge = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Bold,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.1.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
    labelMedium = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Bold,
        fontSize = 12.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.5.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
    labelSmall = TextStyle(
        fontFamily = FontFamily.SansSerif,
        fontWeight = FontWeight.Bold,
        fontSize = 11.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.5.sp,
        lineHeightStyle = DefaultLineHeightStyle,
    ),
)
```

---

## 3. Shape & Corner Radius Hierarchy

This blueprint uses generous, expressive radii (`24dp` on feed cards and topic
rows, `28dp` on dialogs, full pills on interactive controls) paired with crisp
`4dp` corners on dropdown menus and link items:

| Token | Radius | Where Used |
| :--- | :---: | :--- |
| `extraSmall` | `4dp` | Dropdown menus (`Topic Menu Default`), featured link rows (`Featured Link`) |
| `small` | `8dp` | Topic illustration thumbnail containers inside list items |
| `medium` | `16dp` | Hero video cards (`Hero Video`) |
| `large` | `24dp` | **Feed cards (`stacked-card`), Topic list items (`Topic List Item`)** |
| `extraLarge` | `28dp` | **Modal dialogs (`basic dialog`, Settings modal)** |
| `pill` / `full` | `100dp` (50%) | Buttons, Icon toggle buttons, Topic tags, Topic chips, Nav pills, Switch track, Badges |

```kotlin
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Shapes
import androidx.compose.ui.unit.dp

val BlueprintShapes = Shapes(
    extraSmall = RoundedCornerShape(4.dp),
    small = RoundedCornerShape(8.dp),
    medium = RoundedCornerShape(16.dp),
    large = RoundedCornerShape(24.dp),
    extraLarge = RoundedCornerShape(28.dp),
)
```

---

## 4. Spacing & Sizing Primitives

Built on a `4dp` micro-grid and `8dp` base rhythm:

| Token | Value | Application |
| :--- | :---: | :--- |
| `space.xs` | `4dp` | Badge offsets, tight metadata separation |
| `space.sm` | `8dp` | Icon-to-label gap in outlined/dropdown buttons, topic tag spacing, mini-item gap |
| `space.md` | `12dp` | Nav drawer icon-to-label gap, featured link gap, toggle row spacing, 905dp grid gutter |
| `space.lg` | `16dp` | Mobile screen margin & gutter, card inner padding, top app bar horizontal padding, search input gap |
| `space.xl` | `24dp` | Button horizontal padding, desktop/tablet gutter, hero video padding & gap |
| `space.2xl` | `32dp` | Medium (`600–1239dp`) outer screen margins |
| **Min Touch Target** | `48dp × 48dp` | Mandatory hit target for all interactive controls (buttons, tags, icon toggles, radios, checkboxes, switches) |
