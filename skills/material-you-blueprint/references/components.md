# Custom Material 3 Component Specifications

In the *Now in Android* case study, Google deliberately pairs `(custom)`
components alongside standard M3 `(example, do not use)` components to show how
production apps tailor M3 without breaking accessibility or dynamic theming.

---

## 1. Custom vs. Standard M3 Delta Summary

| Component | Standard M3 Default | Blueprint Custom Override |
| :--- | :--- | :--- |
| **Filled / Outlined / Text Buttons** | `primary` container & text | Neutral high-contrast fills (`inverseSurface` for filled; `onBackground` text for outlined/text) so brand color stays focused on selections. |
| **Navigation Active Pill** | `secondaryContainer` | **Light:** `primaryContainer` / `onPrimaryContainer` · **Dark:** `primary` / `onPrimary` (or `onPrimaryContainer` icon accent). |
| **Feed Cards (`stacked-card`)** | `12dp` radius, `surfaceVariant` | **`24dp` radius**, clean `background` fill floating over the tinted gradient backdrop, with 3 densities (`filled`, `compact`, `props-only`). |
| **Topic Tags & Chips** | Standard `AssistChip`/`FilterChip` | `32dp` pill, `labelSmall` Bold, `surfaceVariant` (unfollowed) → `primaryContainer` (light) / `primary` (dark) when followed. |
| **Bookmark & Follow Toggles** | Plain icon button | `40×40dp` circular toggle (`100dp` radius): transparent when off, `primaryContainer` (light) / `primary` (dark) filled circle when on. |
| **Switch** | `52×32dp` M3 switch | Slimmer `48×24dp` pill switch using `primaryContainer` / `onPrimaryContainer` accents with `8%` hover & `12%` focus layers. |

---

## 2. Detailed Component Specs

### Buttons (`button (custom)`)
- **Height:** `40dp` (expand touch target to `48dp` via Compose `minimumInteractiveComponentSize`)
- **Shape:** Full pill (`100dp`)
- **Padding:** `10dp` vertical, `24dp` horizontal (`16dp` trailing when icon is present); `10dp` gap (`8dp` on dropdown buttons)
- **Typography:** `labelLarge` (Roboto Bold 14/20, +0.1sp)
- **Colors:**
  - **Filled (enabled):** Container `inverseSurface` (`#362F30` light / `#ECDFE0` dark), Content `inverseOnSurface`
  - **Filled (disabled):** Container `onSurface @ 12%`, Content `onSurface @ 38%`
  - **Outlined:** Transparent container, `1dp` `outline` border, Content `onBackground`
  - **Text:** Transparent container, Content `onBackground`

### Icon Toggle Buttons (`follow-button`, `save-button`)
- **Size:** `40×40dp` visual circle (`100dp` radius) inside `48×48dp` touch target
- **States:**
  - Unchecked: Transparent fill, `onBackground` or `onSurfaceVariant` icon
  - Checked (Light): `primaryContainer` (`#FFD6FA`) fill, `onPrimaryContainer` (`#36003C`) icon
  - Checked (Dark): `primary` (`#FFA9FE`) fill, `onPrimary` (`#560A5D`) icon
  - Disabled: `onBackground @ 12%` fill, `onSurfaceVariant @ 38%` icon

### Feed Cards (`stacked-card`)
- **Width:** `364dp` baseline on mobile (fills grid column on tablet/desktop)
- **Corner Radius:** `24dp`
- **Container Fill:** `background` (`#FCFCFC` light / `#201A1B` dark) so cards stand out clearly over the dual-layer gradient backdrop
- **3 Densities:**
  1. **`filled` (Full Card, ~414dp):** Optional 16:9 top media image → top row (`headlineSmall` title + `save-button` 40×40dp bookmark toggle) → metadata row (`labelSmall` date • source) → body excerpt (`bodyLarge`) → horizontal row of `TopicTag` pills (`labelSmall`).
  2. **`compact` (~172dp):** Compact thumbnail + `headlineSmall` + metadata + `TopicTag` row (used in dense or saved lists).
  3. **`props-only` (~144dp):** Text-only headline + metadata + `TopicTag` row without image header.

### Topic Tags, Topic Chips & Topic List Items
- **Topic Tag (`Topic Tag`):**
  - Height `32dp`, pill shape, `labelSmall` Bold (`11/16`, +0.5sp, uppercase recommended for scan speed).
  - Unfollowed: `surfaceVariant` container + `onSurfaceVariant` text.
  - Followed: Light `primaryContainer` / `onPrimaryContainer`; Dark `primary` / `onPrimary`.
  - Optional dropdown menu (`Topic Menu Default`): `149dp` min width, `4dp` radius, `surface2` elevation fill, `1dp` `onBackground` border.
- **Topic Chip (`Topic Chip`):**
  - `32dp` height, full pill (`32dp`), `labelSmall` Bold, `1dp` outline when selected/unselected, `12%` state layer fill when off.
- **Topic List Item (`Topic List Item`):**
  - `24dp` radius, `112dp` tall (Default) or `72dp` tall (Mini Topic / Mini Author), `8dp` internal spacing.
  - Left `64dp` icon/avatar slot (supports gradient-masked illustrations or circular author placeholder `XS/SM/MD/LG`), title + description, trailing `follow-button` toggle.
  - Includes a `Loading` skeleton state and `Selected` outline state (for List-Detail master panes on tablet/desktop).

### Navigation Chrome
- **Bottom Navigation Bar (`bottom-nav (custom)` — `0–599dp`):**
  - Height `80dp`, fill `surface`, `labelMedium` Bold labels.
  - Active pill indicator (`20dp`–`100dp` pill): Light `primaryContainer` + `onPrimaryContainer`; Dark `primary` + `onPrimaryContainer` / `onPrimary`.
  - Supports `6dp` small dot badge and `16×16dp` numbered badge in `error` (`#BA1A1A`).
- **Navigation Rail (`Navigation Rail (custom)` — `600–1439dp`):**
  - Width `80dp` (`72dp` grid column), transparent/surface fill, `labelMedium` Bold, identical light/dark active pill shift.
- **Navigation Drawer (`Navigation drawer (custom)` — `1440+dp`):**
  - Width `256dp`, permanent rail-free drawer.
  - `Nav Item`: `232×56dp`, `100dp` pill radius, padding `16dp top/bottom, 16dp start, 24dp end`, `12dp` icon-label gap, `labelLarge` Bold.
  - Selected item: Light `primaryContainer` / `onPrimaryContainer`; Dark `primary` / `onPrimary`.
  - Unselected item: Transparent container / `onSurfaceVariant` icon & text.

### Top App Bar, Tabs, Search, Controls & Dialogs
- **Top App Bar (`top-app-bar`):**
  - Small centered (`64dp` height, `14dp` vertical / `16dp` horizontal padding, optional leading search/back icon + trailing settings icon).
  - Medium (`112dp`) and Large (`152dp`) flat variants for detail headers (`20dp` vertical / `16dp` horizontal padding).
- **2-Tab Bar (`2-Tab bar`):**
  - Height `48dp`, `labelLarge` Bold, `onSurface` active text, `surfaceVariant` subtle container/divider accent (used for *Topics* / *People* switching in Interests).
- **Search Input (`Search Input`):**
  - Height `56dp`, `16dp` internal spacing, clean inline search bar with clear action.
- **Switch (`switch (custom)`):**
  - `48×24dp` track (`31dp`/`80dp` radius), `primaryContainer` / `onPrimaryContainer` active colors, `8%` hover / `12%` focus layers.
- **Radio & Checkbox Buttons:**
  - `24×24dp` icons inside `48dp` touch targets (`Toggle selection` row `64dp` height, `12dp` gap; `App version` row `48dp` height, `20dp` gap).
- **Basic / Settings Dialog (`basic dialog`):**
  - `28dp` corner radius, `surface` fill, `312dp` min width on phone (`460×560dp` centered modal with scrim on `905dp+` screens), `bodyMedium` content, `labelLarge` Bold actions.
- **Hero Video & Featured Links:**
  - `Hero Video`: `16dp` corner radius, `24dp` padding & gap, `primary` accent stroke, `16:9` media slot (`364×206dp` mobile).
  - `Featured Link`: `48dp` row (`4dp` radius, `12dp` gap) or `72dp` `Link card`.

---

## 3. Jetpack Compose Component Templates

```kotlin
import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.RowScope
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Button
import androidx.compose.material3.ButtonDefaults
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.FilledIconToggleButton
import androidx.compose.material3.IconButtonDefaults
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp

/** High-contrast neutral primary CTA button (reserves brand color for selections). */
@Composable
fun BlueprintButton(
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    contentPadding: PaddingValues = PaddingValues(horizontal = 24.dp, vertical = 10.dp),
    content: @Composable RowScope.() -> Unit,
) {
    Button(
        onClick = onClick,
        modifier = modifier,
        enabled = enabled,
        shape = CircleShape,
        colors = ButtonDefaults.buttonColors(
            containerColor = MaterialTheme.colorScheme.inverseSurface,
            contentColor = MaterialTheme.colorScheme.inverseOnSurface,
        ),
        contentPadding = contentPadding,
        content = content,
    )
}

@Composable
fun BlueprintOutlinedButton(
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    content: @Composable RowScope.() -> Unit,
) {
    OutlinedButton(
        onClick = onClick,
        modifier = modifier,
        enabled = enabled,
        shape = CircleShape,
        border = BorderStroke(
            width = 1.dp,
            color = if (enabled) MaterialTheme.colorScheme.outline
            else MaterialTheme.colorScheme.onSurface.copy(alpha = 0.12f),
        ),
        colors = ButtonDefaults.outlinedButtonColors(
            contentColor = MaterialTheme.colorScheme.onBackground,
        ),
        contentPadding = PaddingValues(horizontal = 24.dp, vertical = 10.dp),
        content = content,
    )
}

@Composable
fun BlueprintTextButton(
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    content: @Composable RowScope.() -> Unit,
) {
    TextButton(
        onClick = onClick,
        modifier = modifier,
        enabled = enabled,
        colors = ButtonDefaults.textButtonColors(
            contentColor = MaterialTheme.colorScheme.onBackground,
        ),
        content = content,
    )
}

/** 40dp circular toggle for Follow / Save actions with Light/Dark selection shift. */
@Composable
fun BlueprintIconToggleButton(
    checked: Boolean,
    onCheckedChange: (Boolean) -> Unit,
    isDarkTheme: Boolean,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    icon: @Composable () -> Unit,
    checkedIcon: @Composable () -> Unit = icon,
) {
    val checkedContainer = if (isDarkTheme) {
        MaterialTheme.colorScheme.primary
    } else {
        MaterialTheme.colorScheme.primaryContainer
    }
    val checkedContent = if (isDarkTheme) {
        MaterialTheme.colorScheme.onPrimary
    } else {
        MaterialTheme.colorScheme.onPrimaryContainer
    }

    FilledIconToggleButton(
        checked = checked,
        onCheckedChange = onCheckedChange,
        modifier = modifier,
        enabled = enabled,
        colors = IconButtonDefaults.iconToggleButtonColors(
            checkedContainerColor = checkedContainer,
            checkedContentColor = checkedContent,
            containerColor = Color.Transparent,
            contentColor = MaterialTheme.colorScheme.onBackground,
            disabledContainerColor = if (checked) {
                MaterialTheme.colorScheme.onBackground.copy(alpha = 0.12f)
            } else {
                Color.Transparent
            },
        ),
    ) {
        if (checked) checkedIcon() else icon()
    }
}

/** Expressive 24dp-radius feed card designed to float cleanly over gradient backdrops. */
@Composable
fun BlueprintFeedCard(
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit,
) {
    Card(
        onClick = onClick,
        modifier = modifier,
        shape = RoundedCornerShape(24.dp),
        colors = CardDefaults.cardColors(
            containerColor = MaterialTheme.colorScheme.background,
        ),
    ) {
        content()
    }
}
```
