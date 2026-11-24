# Settings

Open **Settings** at the bottom of the **Hardware & Pro Tools** section of the sidebar. The page is titled **Settings & Appearance**.

![Settings: display and pop-out controls, 23 curated theme presets, quiet hours and alert thresholds, and the Companion Remote Server](images/settings-macos.png)

## Display, VFD, Refresh & Popout

This card holds controls that used to sit in the top bar and sidebar.

| Control | Options |
| :--- | :--- |
| Display | Color, Mono, Tint |
| VFD color | Auto, Amber, Green, Cyan |
| Refresh rate | 4Hz, 2Hz, 1Hz, 0.5Hz |
| Gaming Mode | Turn on |
| Popout Mini-Monitor | Launch Popout Window, Reset Popout Position, Reset Confirmations, Skin |

Gaming Mode pauses background shaders and throttles background processes. See [Pop-outs and Skins](Pop-outs-and-Skins) for the pop-out controls.

## Appearance & 23 Curated Themes

This card has the theme presets and these options:

- Enable Crystal-Glass Backdrop
- Visual Bloom (VFD Phosphor & Trace Glow), with Bloom Level and Display Saturation
- Smooth Graph Curves (Cubic Bezier)
- Density
- Curated Theme Presets

See [Themes](Themes) for the full preset list.

### Density

**Density** has two values: **Comfortable** (the default) and **Compact**. It scales the spacing only.

## Interactive Color Wheel & Custom Preset Studio

Set the accent, text, window, surface and sidebar colors, or save your own theme. See [Themes](Themes#make-a-custom-preset).

## Automation, Quiet Hours & Alert Thresholds

This card controls automatic background throttling, quiet hours for notifications, and alert triggers.

- **Enable Quiet Hours Window**, with a start and end time (HH:MM).
- **Auto-Balance High-CPU Processes** lowers processes above 80% CPU to nice +10.
- **Throttle Idle Background Processes** sets idle background processes to nice +19.
- Alert thresholds for CPU %, Memory %, Thermal (C) and Disk %.
- **Webhook URL** for alerts.

From a terminal, `nexus alerts status` checks the alert thresholds now and `nexus rules status` checks the automation rules now. See [CLI and TUI](CLI-and-TUI).

## Companion Remote Server

The Companion Remote Server streams encrypted telemetry. It advertises over Bonjour (`_nexus-remote._tcp`, port 51843) and uses ChaCha20-Poly1305.

- **Start Remote Server** starts it.
- **Allow Tailscale / CGNAT peers (100.64.0.0/10)** lets peers in that range connect.
- **Advertise via Bonjour (dns-sd -R)** turns the Bonjour advertisement on or off.

When the server is stopped, the status line reports that the private RFC1918 and link-local policy is active. From a terminal, `nexus remote --port 51843` runs the same server.

## Where settings are stored

Settings live in `preferences.json`. See [Getting Started](Getting-Started#first-launch) for the folder on each platform. The `NEXUS_PREFS_PATH` environment variable points Nexus at a different preferences file. The pages folder moves with it.
