# Themes

Nexus ships 23 theme presets. You pick one in [Settings](Settings), in the **Appearance & 23 Curated Themes** card. You can also make your own preset with the color wheel.

![Six theme presets in a 3 by 2 grid, each showing the top of the Dashboard. Top row: Nexus Default, Clean Light, Cherry Blossom. Bottom row: Neon, Outer Space, Solarized Light](images/theme-presets-macos.png)

## The 23 presets

The source lists the presets in one array (`crates/nexus-ui/src/theme.rs`, lines 377 to 401). It marks three of them as KDE presets (`is_kde`, lines 683 to 688). The tables below keep the source order. The Mode column comes from the `is_dark` value of each preset.

### Nexus presets

| # | Preset | Mode |
| :--- | :--- | :--- |
| 1 | Nexus Default | Follows the system: dark or light |
| 2 | Crystal Glass | Dark |
| 3 | Clean Light | Light |
| 4 | Neon | Dark |
| 5 | Cherry Blossom | Light |
| 6 | Dark Sakura | Dark |
| 7 | Anime | Dark |
| 8 | Futuristic | Dark |
| 9 | Outer Space | Dark |
| 10 | Minimalist | Light |
| 11 | Deep Dark | Dark |
| 12 | Magical | Dark |
| 13 | Techno | Dark |
| 14 | Ocean Depth | Dark |
| 15 | Sunset | Dark |
| 16 | Arctic | Light |
| 17 | Dracula | Dark |
| 18 | Solarized Dark | Dark |
| 19 | Solarized Light | Light |
| 20 | Nord | Dark |

### KDE presets

| # | Preset | Colors |
| :--- | :--- | :--- |
| 21 | KDE Breeze Dark | The Breeze Dark color scheme |
| 22 | KDE Breeze Light | The Breeze Light color scheme |
| 23 | KDE System Scheme | Reads your scheme from `~/.config/kdeglobals` on Linux. If Nexus cannot read it, it uses Breeze Dark |

The Breeze colors come from the published Breeze color scheme files (LGPL-2.0-or-later, KDE contributors).

## Change the theme

1. Open **Settings** in the sidebar.
2. In the **Appearance & 23 Curated Themes** card, scroll the **Curated Theme Presets** list.
3. Click a preset. The window changes at once.

![The Settings theme picker. The selected preset changes from Default to Clean Light to Neon to Cherry Blossom and the window colors change with each one](images/theme-switch.gif)

## Make a custom preset

The **Interactive Color Wheel & Custom Preset Studio** card in Settings sets the accent, text, window, surface and sidebar colors.

- **Save as Named Preset** stores your colors as a custom preset.
- **Reset to Built-In Preset** returns to the colors of the built-in preset.
- **Export Preset JSON** writes the active preset as JSON text. **Import Custom Preset JSON** reads a preset back from JSON text.

## Other appearance options

The same Settings card has these options:

- **Enable Crystal-Glass Backdrop**
- **Visual Bloom (VFD Phosphor & Trace Glow)**, with Bloom Level and Display Saturation
- **Smooth Graph Curves (Cubic Bezier)**
- **Density**: Comfortable or Compact. See [Settings](Settings#density).
