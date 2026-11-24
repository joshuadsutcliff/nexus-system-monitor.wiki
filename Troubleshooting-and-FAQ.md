# Troubleshooting and FAQ

## First steps for any problem

1. Run `nexus doctor`. It audits sensors, shaders and skins.
2. Open **Honesty & Provenance** in the sidebar. It shows the state, quality tier and source of each sensor, and the permission cards.
3. If the problem stays, open an [issue](https://github.com/joshuadsutcliff/nexus-system-monitor/issues). Give your platform, the Nexus version and the output of `nexus doctor`.

## A sensor shows no value

Some sensors need a permission. Without it, Nexus marks the sensor as unavailable and shows no value. It does not show a zero. Nexus shows a card that names the permission and links to the right settings page. See [Getting Started](Getting-Started#permissions).

## Wi-Fi network names are hidden on macOS

macOS hides Wi-Fi network names until you grant Location Services to Nexus. The Wireless & LAN Radar view shows a Location Services card. In the terminal, `nexus wireless` shows the name as `Redacted (Location Services)`.

## Disk Space cannot see some folders on macOS

Grant Full Disk Access. The **Open Full Disk Access** button opens the right page in System Settings, under Privacy & Security. Nexus needs it to measure protected folders such as `~/Library/Containers`.

## A tile shows "Missing sensor"

The tile points to a sensor that this computer does not have, or that is gone. This can happen after the 0.10.0 layout migration or after you import a page from another computer. Click **Edit**, then click **Configure** on the tile to pick another sensor. You can also remove the section that holds it. See [Pages and Edit Mode](Pages-and-Edit-Mode).

## A page import fails

Import checks the file before it adds a page. If a check fails, the page list does not change. The message names the cause. The table in [Pages and Edit Mode](Pages-and-Edit-Mode#export-and-import) lists each message. Two common cases:

- **"This page needs a newer Nexus."** The file is from a newer version. Update Nexus. See [Updates and Signatures](Updates-and-Signatures).
- **"The file is larger than 1 MiB, so it is not a Nexus page."** The file is not a page export.

You also cannot import while a Save or Discard prompt is open. Close the prompt first.

## Save is not available for a page

A page from a newer version of Nexus is kept as it is, and Save stays blocked for it. The edit bar shows the reason.

## A page file is damaged

Pages are stored in the `pages` folder next to `preferences.json`. Each page has a `.bak` copy. After a failed load, Nexus keeps the bad file as `<PageId>.json.corrupt-<timestamp>`.

## Windows shows a SmartScreen warning

The Windows installers are not code-signed, so SmartScreen shows a warning. See [Installation](Installation).

## The `nexus` command is not found on macOS

After a DMG install, the binary is at `/Applications/Nexus System Monitor.app/Contents/MacOS/nexus`. Add that folder to your `PATH`, or use a NexusCLI archive. See [CLI and TUI](CLI-and-TUI).

## FAQ

**Can I share a page?** Yes. Use **Export Page...** to save a `.nexuspage` file. Another user can add it with **Import Page...**.

**Can I get the old Dashboard back?** The Dashboard page has **Reset to template**. It restores the default Dashboard.

**Why does the Apple Silicon view have another name on my PC?** On Windows and Linux the view is called **SoC & Thermals**.

**Does Nexus have a terminal mode?** Yes. Run `nexus tui`. See [CLI and TUI](CLI-and-TUI).

**How do I report a bug?** Open an [issue](https://github.com/joshuadsutcliff/nexus-system-monitor/issues) with your platform, the Nexus version and the output of `nexus doctor`.
