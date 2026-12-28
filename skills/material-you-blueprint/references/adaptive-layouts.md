# Adaptive Layouts, Breakpoints & UX States

Exact responsive grid definitions, navigation chrome transitions, canonical
multi-pane layouts, and system states extracted from the `Layout Breakpoints`
and `Layout Examples` pages.

---

## 1. Five-Tier Responsive Breakpoint Matrix

| Tier | Viewport Width | Columns | Margin / Offset | Gutter | Navigation Chrome | Top Bar | Canonical Content Pattern |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :--- |
| **Extra Small (Phone)** | `0–599dp` (360–412dp ref) | 4 (auto) | `16dp` | `16dp` | **Bottom Navigation Bar** (`80dp` height; `56dp` grid row) | `56–64dp` | Single-column feed (`380dp` body width at `412dp`), stacked topic/author lists |
| **Small (Foldable / Small Tablet)** | `600–904dp` | 8 (`46dp` or auto) | `32dp` | `16dp` | **Navigation Rail** (`72–80dp` width) | `56dp` | 2-column staggered/grid feed |
| **Medium (Tablet Landscape)** | `905–1239dp` (905×724dp ref) | 12 (`52dp` or auto) | `32dp` (`24dp` auto) | `12dp` (`24dp` auto) | **Navigation Rail** (`80dp` width) | `52dp` | 2-column feed OR **List-Detail 2-pane** (`399dp` list + `362dp` detail pane) |
| **Medium-Large (Large Tablet / Small Desktop)** | `1240–1439dp` | 12 (auto) | `200dp` | `24dp` | **Navigation Rail** (`72–80dp` width) | `56dp` | Centered multi-column feed or spacious List-Detail |
| **Large (Desktop / Wide)** | `1440+dp` (1440×900dp ref) | 12 (`72dp` fixed) | `28dp` (past drawer) | `24dp` | **Permanent Navigation Drawer** (`256dp` width) | `52–56dp` | `1080dp` max-width centered multi-column content canvas |

### Mapping to Jetpack Compose `WindowWidthSizeClass`
- **Compact (`< 600dp`):** Bottom `NavigationBar`, 1-column feed, full-screen detail navigation, `312dp` modal dialogs.
- **Medium (`600–839dp`) & Early Expanded (`840–1439dp`):** Left `NavigationRail` (`80dp`), 2–3 column `LazyVerticalStaggeredGrid` (min cell width `300dp`), List-Detail two-pane on Interests/Topics/Authors (`905dp+`), centered `460×560dp` Settings dialog with scrim.
- **Extra-Wide (`1440dp+`):** Permanent `NavigationDrawer` (`256dp`), `1080dp` centered content column, 3-column feed grid, `460×560dp` centered Settings dialog.

---

## 2. Screen-by-Screen Surface & Backdrop Rules

| Screen Destination | Backdrop Surface | Mobile (`412dp`) | Tablet (`905dp`) | Desktop (`1440dp`) |
| :--- | :--- | :--- | :--- | :--- |
| **For You (Onboarding & Feed)** | **Gradient Background** | Inline onboarding picker above 1-col feed | `80dp` rail + inline onboarding + 2-col feed | `256dp` drawer + `1080dp` centered body |
| **For You (Filtered)** | **Gradient Background** | Filter bar + 1-col feed | `80dp` rail + filter bar + 2-col feed | `256dp` drawer + filter bar + multi-col feed |
| **Saved** | **Gradient Background** | 1-col saved feed cards | `80dp` rail + 2-col saved feed | `256dp` drawer + multi-col saved feed |
| **Interests (Topics / People)** | **Flat `surface`** | 2-tab bar (`Topics`/`People`) + list | `80dp` rail + 2-pane List (`399dp`) & Detail (`362dp`) | `256dp` drawer + wide 2-pane List-Detail |
| **Topic / Author Detail** | **Flat `surface`** | Full-screen pushed detail view | Right detail pane (`362dp`+) | Right detail pane inside `1080dp` canvas |
| **Search** | **Flat `surface`** | Full-width `56dp` search input + results | `80dp` rail + `120dp` top header + results | Top search bar + `1126dp` results column |
| **Settings** | **Dialog over Scrim** | Full/compact modal (`surface`, `28dp` radius) | `460×560dp` centered dialog over scrim | `460×560dp` centered dialog over scrim |

---

## 3. Canonical UX States (`Errors & Loading`)

Design every feed and collection screen with all four system states:

1. **Inline Onboarding (Non-Blocking)**
   - Never gate the app behind a forced multi-step onboarding wizard.
   - Render an inline card/header directly inside the *For You* destination:
     - Title (`titleLarge` / `headlineMedium`): *"What are you interested in?"*
     - Subtitle (`bodyMedium`): *"Updates from topics you follow will appear here. Follow some things to get started."*
     - Interactive horizontal/multi-row chip/avatar grid for topics & people
     - Primary neutral pill CTA (`BlueprintButton`): *"Done"*
     - Live preview feed cards visible immediately below as selections toggle.
2. **Loading State**
   - Use a lightweight centered branded progress indicator (`Loader`) overlaid
     cleanly without shifting navigation chrome or top app bar layout.
   - Support per-item skeleton loading (`Topic List Item` `Loading=True`) for
     incremental updates.
3. **Empty State**
   - Center a friendly vector illustration paired with a concise heading and
     actionable explanation:
     - Example (*Saved*): **"No saved updates"** / *"Updates you save will be stored here to read later."*
4. **Offline / Error State**
   - Keep navigation chrome intact so the user can switch to cached tabs.
   - Display a clear inline illustration, title (**"Error"**), and plain-language
     cause (*"You aren't connected to the internet"*), plus a retry trigger when
     applicable.

---

## 4. Jetpack Compose Adaptive Scaffold Pattern

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.lazy.staggeredgrid.LazyVerticalStaggeredGrid
import androidx.compose.foundation.lazy.staggeredgrid.StaggeredGridCells
import androidx.compose.material3.Scaffold
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp

enum class BlueprintNavigationType {
    BOTTOM_BAR,       // 0–599dp
    NAVIGATION_RAIL,  // 600–1439dp
    PERMANENT_DRAWER, // 1440+dp
}

fun navigationTypeForWidth(windowWidth: Dp): BlueprintNavigationType = when {
    windowWidth < 600.dp -> BlueprintNavigationType.BOTTOM_BAR
    windowWidth < 1440.dp -> BlueprintNavigationType.NAVIGATION_RAIL
    else -> BlueprintNavigationType.PERMANENT_DRAWER
}

fun contentHorizontalMargin(windowWidth: Dp): Dp = when {
    windowWidth < 600.dp -> 16.dp
    windowWidth < 1240.dp -> 32.dp
    windowWidth < 1440.dp -> 200.dp
    else -> 28.dp
}

@Composable
fun BlueprintAdaptiveShell(
    windowWidth: Dp,
    useGradientBackdrop: Boolean,
    bottomBar: @Composable () -> Unit,
    navigationRail: @Composable () -> Unit,
    permanentDrawer: @Composable () -> Unit,
    topBar: @Composable () -> Unit,
    content: @Composable (PaddingValues) -> Unit,
) {
    val navType = navigationTypeForWidth(windowWidth)

    val shellContent: @Composable () -> Unit = {
        Scaffold(
            containerColor = Color.Transparent,
            topBar = topBar,
            bottomBar = {
                if (navType == BlueprintNavigationType.BOTTOM_BAR) bottomBar()
            },
        ) { innerPadding ->
            Row(modifier = Modifier.fillMaxSize()) {
                when (navType) {
                    BlueprintNavigationType.NAVIGATION_RAIL -> navigationRail()
                    BlueprintNavigationType.PERMANENT_DRAWER -> {
                        Box(modifier = Modifier.width(256.dp)) { permanentDrawer() }
                    }
                    BlueprintNavigationType.BOTTOM_BAR -> Unit
                }
                Box(
                    modifier = Modifier.weight(1f).fillMaxSize(),
                    contentAlignment = Alignment.TopCenter,
                ) {
                    Box(modifier = Modifier.widthIn(max = 1080.dp).fillMaxSize()) {
                        content(innerPadding)
                    }
                }
            }
        }
    }

    if (useGradientBackdrop) {
        BlueprintGradientBackground { shellContent() }
    } else {
        shellContent()
    }
}

/** Adaptive feed grid: 1 col on phone, 2–3 cols on tablet/desktop. */
@Composable
fun BlueprintAdaptiveFeedGrid(
    windowWidth: Dp,
    modifier: Modifier = Modifier,
    content: androidx.compose.foundation.lazy.staggeredgrid.LazyStaggeredGridScope.() -> Unit,
) {
    val gutter = if (windowWidth < 905.dp) 16.dp else 24.dp
    val margin = contentHorizontalMargin(windowWidth)

    LazyVerticalStaggeredGrid(
        columns = StaggeredGridCells.Adaptive(minSize = 300.dp),
        modifier = modifier,
        contentPadding = PaddingValues(horizontal = margin, vertical = 16.dp),
        horizontalArrangement = Arrangement.spacedBy(gutter),
        verticalItemSpacing = 16.dp,
        content = content,
    )
}
```
