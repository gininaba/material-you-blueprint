# Color System, Theming & Gradient Backdrops

All color roles, tonal palettes, surface elevation overlays, and gradient recipes
below are extracted directly from the *Now in Android* Material You case study.

---

## 1. Seed & Key Colors

Generated with Material Theme Builder and refined with a custom Neutral set for
cleaner, higher-clarity surfaces:

| Role | Key Hex | Visual Character |
| :--- | :--- | :--- |
| **Seed / Primary** | `#8C4190` | Expressive plum purple |
| **Secondary** | `#FF8456` | Warm coral orange |
| **Tertiary** | `#B3E9FF` | Crisp sky cyan |
| **Error** | `#BA1A1A` | High-contrast crimson |
| **Neutral (Altered)** | `#201A1B` | Deep warm charcoal |
| **Neutral Variant** | `#665B63` | Muted plum-gray |

> **Accessibility rule:** Whenever you customize a tonal palette beyond what
> Material Theme Builder generates dynamically (such as the altered Neutral set
> here), verify contrast ratios for every paired `color` / `onColor` role before
> shipping (≥ 4.5:1 for body text, ≥ 3:1 for large text and UI controls).

---

## 2. Semantic Color Schemes (Light & Dark)

| M3 Token | Light (`sys/light`) | Dark (`sys/dark`) | Tonal Mapping (Light / Dark) |
| :--- | :---: | :---: | :--- |
| `primary` | `#8B418F` | `#FFA9FE` | Primary40 / Primary80 |
| `onPrimary` | `#FFFFFF` | `#560A5D` | Primary100 / Primary20 |
| `primaryContainer` | `#FFD6FA` | `#702776` | Primary90 / Primary30 |
| `onPrimaryContainer` | `#36003C` | `#FFD6FA` | Primary10 / Primary90 |
| `secondary` | `#A23F16` | `#FFB59B` | Secondary40 / Secondary80 |
| `onSecondary` | `#FFFFFF` | `#5B1A00` | Secondary100 / Secondary20 |
| `secondaryContainer` | `#FFDBCF` | `#812800` | Secondary90 / Secondary30 |
| `onSecondaryContainer` | `#380D00` | `#FFDBCF` | Secondary10 / Secondary90 |
| `tertiary` | `#006780` | `#5DD5FC` | Tertiary40 / Tertiary80 |
| `onTertiary` | `#FFFFFF` | `#003544` | Tertiary100 / Tertiary20 |
| `tertiaryContainer` | `#B8EAFF` | `#004D61` | Tertiary90 / Tertiary30 |
| `onTertiaryContainer` | `#001F28` | `#B8EAFF` | Tertiary10 / Tertiary90 |
| `error` | `#BA1A1A` | `#FFB4AB` | Error40 / Error80 |
| `onError` | `#FFFFFF` | `#690005` | Error100 / Error20 |
| `errorContainer` | `#FFDAD6` | `#93000A` | Error90 / Error30 |
| `onErrorContainer` | `#410002` | `#FFDAD6` | Error10 / Error90 |
| `background` | `#FCFCFC` | `#201A1B` | Neutral99 / Neutral10 |
| `onBackground` | `#201A1B` | `#ECDFE0` | Neutral10 / Neutral90 |
| `surface` | `#FCFCFC` | `#201A1B` | Neutral99 / Neutral10 |
| `onSurface` | `#201A1B` | `#ECDFE0` | Neutral10 / Neutral90 |
| `surfaceVariant` | `#EDDEE8` | `#4D444C` | NeutralVariant90 / NeutralVariant30 |
| `onSurfaceVariant` | `#4D444C` | `#D0C3CC` | NeutralVariant30 / NeutralVariant80 |
| `outline` | `#7F747C` | `#998D96` | NeutralVariant50 / NeutralVariant60 |
| `inverseSurface` | `#362F30` | `#ECDFE0` | Neutral20 / Neutral90 |
| `inverseOnSurface` | `#FAEEEF` | `#201A1B` | Neutral95 / Neutral10 |
| `inversePrimary` | `#FFA9FE` | `#8B418F` | Primary80 / Primary40 |
| `surfaceTint` | `#8B418F` | `#FFA9FE` | Primary40 / Primary80 |
| `shadow` | `#000000` | `#000000` | Neutral0 / Neutral0 |

---

## 3. Tonal Surface Elevation Overlays

Instead of relying purely on drop shadows, elevated surfaces blend a primary
surface tint over the base surface:

| Level | Light Formula | Dark Formula | Typical Use |
| :--- | :--- | :--- | :--- |
| **Surface 1** | `#FFFBFF` + `#8B418F` @ 5% | `#201A1B` + `#FFA8FE` @ 5% + `#CFC4C5` @ 2% | Subtle cards, top bars when scrolled |
| **Surface 2** | `#FFFBFF` + `#8B418F` @ 8% | `#201A1B` + `#FFA8FE` @ 8% + `#CFC4C5` @ 2% | Dropdown menus (`Topic Menu Default`), bottom nav |
| **Surface 3** | `#FFFBFF` + `#8B418F` @ 11% | `#201A1B` + `#FFA8FE` @ 11% + `#CFC4C5` @ 2% | Dialogs, elevated containers |
| **Surface 4** | `#FFFBFF` + `#8B418F` @ 12% | `#201A1B` + `#FFA8FE` @ 12% + `#CFC4C5` @ 2% | High-emphasis menus |
| **Surface 5** | `#FFFBFF` + `#8B418F` @ 14% | `#201A1B` + `#FFA8FE` @ 14% + `#CFC4C5` @ 2% | Floating toolbars / overlays |

### Interactive State Layer Opacities
- **Hover:** `8%` (`0.08`) of content/primary color
- **Focus / Pressed:** `12%` (`0.12`) of content/primary color
- **Dragged / High-emphasis Pressed:** `16%` (`0.16`)
- **Disabled Container:** `12%` (`0.12`) of `onBackground` / `onSurface`
- **Disabled Content:** `38%` (`0.38`) of `onSurface`

---

## 4. Dynamic-Themeable Gradient Recipes

### A. Dual-Layer Screen Background Gradient
Used exclusively on top-level discovery/feed destinations (*For You*, *Saved*).
Constructed from semantic roles rather than hardcoded hexes so it automatically
adapts when Android 12+ Dynamic Color is active:

- **Light Mode:**
  - Base fill: `inverseOnSurface` (`#FAEEEF`)
  - Overlay container (`alpha = 0.5f`):
    - Top linear gradient: `inverseOnSurface` fading `100% → 0%` across `0% → 72%`
    - Bottom linear gradient: `primaryContainer` (`#FFD6FA`) fading `0% → 100%` across `26% → 100%`
- **Dark Mode:**
  - Base fill: `surface` / `inverseOnSurface` (`#201A1B`)
  - Overlay container (`alpha = 0.5f`):
    - Top linear gradient: `primaryContainer` (`#702776`) fading `100% → 0%` across `0% → 72%`
    - Bottom linear gradient: `inverseOnSurface` (`#201A1B`) fading `0% → 100%` across `26% → 100%`

### B. Illustration & Brand Accent Gradients
Used inside masked topic illustrations and decorative hero accents:
- **Primary + Secondary (`Gradient/Primary+Secondary`):** Linear `#FFA8FF` (0%) → `#FF8B5E` (100%)
- **Tertiary + Primary (`Gradient/Tertiary+Primary`):** Linear `#5DD5FC` (0%) → `#FFA9FE` (100%)

> **Figma-to-Code Tip:** Build illustrations using semantic tint masks rather
> than baked gradient bitmaps when possible, so alternate brand or wallpaper
> themes recolor them dynamically (note: nested mask groups increase raw SVG
> size, so flatten or tint programmatically in Compose `VectorPainter` / `Brush`).

---

## 5. Android System Accent Palette (Wallpaper / Dynamic Color Reference)

When targeting Android 12+ wallpaper-derived accents or system UI surfaces:

| System Token | Light | Dark |
| :--- | :---: | :---: |
| `color-accent-primary` | `#FFD8EC` | `#FFD8EC` |
| `color-accent-primary-variant` | `#A62784` | `#FF7ED2` |
| `color-accent-secondary` | `#FBD9EA` | `#FBD9EA` |
| `color-accent-secondary-variant` | `#715765` | `#C1A3B2` |
| `color-accent-tertiary` | `#FFDBCB` | `#FFDBCB` |
| `color-accent-tertiary-variant` | `#80543D` | `#D69F84` |
| `color-background` | `#F9EEF1` | `#1F1A1C` |
| `color-surface` | `#FFF8F8` | `#342F31` |
| `color-surface-variant` | `#EAE0E3` | `#4B4548` |
| `text-color-primary` | `#1F1A1C` | `#F9EEF1` |
| `text-color-secondary` | `#4F4349` | `#D3C2C9` |

---

## 6. Jetpack Compose Implementation

```kotlin
import android.os.Build
import androidx.compose.foundation.background
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.dynamicDarkColorScheme
import androidx.compose.material3.dynamicLightColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.runtime.Immutable
import androidx.compose.runtime.staticCompositionLocalOf
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.drawWithCache
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import kotlin.math.tan

val BlueprintLightColorScheme = lightColorScheme(
    primary = Color(0xFF8B418F),
    onPrimary = Color(0xFFFFFFFF),
    primaryContainer = Color(0xFFFFD6FA),
    onPrimaryContainer = Color(0xFF36003C),
    secondary = Color(0xFFA23F16),
    onSecondary = Color(0xFFFFFFFF),
    secondaryContainer = Color(0xFFFFDBCF),
    onSecondaryContainer = Color(0xFF380D00),
    tertiary = Color(0xFF006780),
    onTertiary = Color(0xFFFFFFFF),
    tertiaryContainer = Color(0xFFB8EAFF),
    onTertiaryContainer = Color(0xFF001F28),
    error = Color(0xFFBA1A1A),
    onError = Color(0xFFFFFFFF),
    errorContainer = Color(0xFFFFDAD6),
    onErrorContainer = Color(0xFF410002),
    background = Color(0xFFFCFCFC),
    onBackground = Color(0xFF201A1B),
    surface = Color(0xFFFCFCFC),
    onSurface = Color(0xFF201A1B),
    surfaceVariant = Color(0xFFEDDEE8),
    onSurfaceVariant = Color(0xFF4D444C),
    outline = Color(0xFF7F747C),
    inverseSurface = Color(0xFF362F30),
    inverseOnSurface = Color(0xFFFAEEEF),
    inversePrimary = Color(0xFFFFA9FE),
    surfaceTint = Color(0xFF8B418F),
)

val BlueprintDarkColorScheme = darkColorScheme(
    primary = Color(0xFFFFA9FE),
    onPrimary = Color(0xFF560A5D),
    primaryContainer = Color(0xFF702776),
    onPrimaryContainer = Color(0xFFFFD6FA),
    secondary = Color(0xFFFFB59B),
    onSecondary = Color(0xFF5B1A00),
    secondaryContainer = Color(0xFF812800),
    onSecondaryContainer = Color(0xFFFFDBCF),
    tertiary = Color(0xFF5DD5FC),
    onTertiary = Color(0xFF003544),
    tertiaryContainer = Color(0xFF004D61),
    onTertiaryContainer = Color(0xFFB8EAFF),
    error = Color(0xFFFFB4AB),
    onError = Color(0xFF690005),
    errorContainer = Color(0xFF93000A),
    onErrorContainer = Color(0xFFFFDAD6),
    background = Color(0xFF201A1B),
    onBackground = Color(0xFFECDFE0),
    surface = Color(0xFF201A1B),
    onSurface = Color(0xFFECDFE0),
    surfaceVariant = Color(0xFF4D444C),
    onSurfaceVariant = Color(0xFFD0C3CC),
    outline = Color(0xFF998D96),
    inverseSurface = Color(0xFFECDFE0),
    inverseOnSurface = Color(0xFF201A1B),
    inversePrimary = Color(0xFF8B418F),
    surfaceTint = Color(0xFFFFA9FE),
)

@Immutable
data class BlueprintGradientColors(
    val top: Color = Color.Unspecified,
    val bottom: Color = Color.Unspecified,
    val container: Color = Color.Unspecified,
)

val LocalGradientColors = staticCompositionLocalOf { BlueprintGradientColors() }

@Composable
fun BlueprintTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit,
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> BlueprintDarkColorScheme
        else -> BlueprintLightColorScheme
    }

    val gradientColors = if (darkTheme) {
        BlueprintGradientColors(
            top = colorScheme.primaryContainer.copy(alpha = 0.5f),
            bottom = colorScheme.inverseOnSurface.copy(alpha = 0.5f),
            container = colorScheme.surface,
        )
    } else {
        BlueprintGradientColors(
            top = colorScheme.inverseOnSurface.copy(alpha = 0.5f),
            bottom = colorScheme.primaryContainer.copy(alpha = 0.5f),
            container = colorScheme.inverseOnSurface,
        )
    }

    CompositionLocalProvider(LocalGradientColors provides gradientColors) {
        MaterialTheme(
            colorScheme = colorScheme,
            typography = BlueprintTypography,
            shapes = BlueprintShapes,
            content = content,
        )
    }
}

@Composable
fun BlueprintGradientBackground(
    modifier: Modifier = Modifier,
    gradientColors: BlueprintGradientColors = LocalGradientColors.current,
    content: @Composable () -> Unit,
) {
    Surface(
        color = gradientColors.container,
        modifier = modifier.fillMaxSize(),
    ) {
        Box(
            modifier = Modifier
                .fillMaxSize()
                .drawWithCache {
                    val offset = size.height * tan(Math.toRadians(11.06).toFloat())
                    val start = Offset(size.width / 2f + offset / 2f, 0f)
                    val end = Offset(size.width / 2f - offset / 2f, size.height)

                    val topGradient = Brush.linearGradient(
                        0f to gradientColors.top,
                        0.72f to Color.Transparent,
                        start = start,
                        end = end,
                    )
                    val bottomGradient = Brush.linearGradient(
                        0.26f to Color.Transparent,
                        1f to gradientColors.bottom,
                        start = start,
                        end = end,
                    )
                    onDrawBehind {
                        drawRect(topGradient)
                        drawRect(bottomGradient)
                    }
                },
        ) {
            content()
        }
    }
}
```

---

## 7. Web / CSS Custom Properties Mapping

```css
:root {
  --myb-primary: #8B418F;
  --myb-on-primary: #FFFFFF;
  --myb-primary-container: #FFD6FA;
  --myb-on-primary-container: #36003C;
  --myb-secondary: #A23F16;
  --myb-secondary-container: #FFDBCF;
  --myb-tertiary: #006780;
  --myb-tertiary-container: #B8EAFF;
  --myb-surface: #FCFCFC;
  --myb-on-surface: #201A1B;
  --myb-surface-variant: #EDDEE8;
  --myb-on-surface-variant: #4D444C;
  --myb-outline: #7F747C;
  --myb-inverse-surface: #362F30;
  --myb-inverse-on-surface: #FAEEEF;
  --myb-gradient-bg:
    linear-gradient(191deg, color-mix(in srgb, var(--myb-inverse-on-surface) 50%, transparent) 0%, transparent 72%),
    linear-gradient(191deg, transparent 26%, color-mix(in srgb, var(--myb-primary-container) 50%, transparent) 100%),
    var(--myb-inverse-on-surface);
}

[data-theme="dark"] {
  --myb-primary: #FFA9FE;
  --myb-on-primary: #560A5D;
  --myb-primary-container: #702776;
  --myb-on-primary-container: #FFD6FA;
  --myb-surface: #201A1B;
  --myb-on-surface: #ECDFE0;
  --myb-surface-variant: #4D444C;
  --myb-on-surface-variant: #D0C3CC;
  --myb-outline: #998D96;
  --myb-inverse-surface: #ECDFE0;
  --myb-inverse-on-surface: #201A1B;
  --myb-gradient-bg:
    linear-gradient(191deg, color-mix(in srgb, var(--myb-primary-container) 50%, transparent) 0%, transparent 72%),
    linear-gradient(191deg, transparent 26%, color-mix(in srgb, var(--myb-inverse-on-surface) 50%, transparent) 100%),
    var(--myb-surface);
}
```
