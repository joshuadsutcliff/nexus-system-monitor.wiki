# Getting Started

This guide walks through first launch, OS sensor permissions, and creating your first custom page. For platform downloads, see [Installation](Installation).

## First Launch

Nexus opens directly on the **Dashboard**. The sidebar groups all 18 views into four sections: **Overview**, **Apps & Processes**, **Storage & Network**, and **Hardware & Pro Tools** (see [Dashboard and Views](Dashboard-and-Views)).

When upgrading from an earlier release, v0.10.0 migrates your previous dashboard layout into a custom page automatically. If a migrated tile references a sensor unavailable on your hardware, Nexus labels it **Missing sensor** rather than substituting CPU metrics.

Settings live in `preferences.json` alongside a `pages/` directory:

| Platform | Configuration Folder |
| :--- | :--- |
| **macOS** | `~/Library/Application Support/NexusSystemMonitor` |
| **Linux** | `$XDG_DATA_HOME/NexusSystemMonitor` or `~/.local/share/NexusSystemMonitor` |
| **Windows** | `%APPDATA%\NexusSystemMonitor` or `%LOCALAPPDATA%\NexusSystemMonitor` |

## OS Permissions

Protected sensors require explicit OS permissions. When a permission is missing, Nexus marks the sensor unavailable, displays no fabricated value, and provides a direct link to the corresponding system settings pane.

On macOS, the two most common permissions are:
- **Full Disk Access:** Required by Disk Space to inspect protected directories such as `~/Library/Containers`.
- **Location Services:** Required by macOS to expose the active Wi-Fi SSID.

Open **Honesty & Provenance** in the sidebar to see every permission card and direct System Settings shortcut in one place.

![The Honesty and Provenance view on macOS. The Permissions and Feature Unlock Guide lists Full Disk Access, App Management, Location Services, Login Items and Extensions, and Root Daemons and Kernel Sockets, each with a button](images/honesty-macos.png)

## Quick Walkthrough: Add a Thermals Page

1. Open the page menu (**...** at the top right, or right-click any page in the sidebar).
2. Select **Add Page...**.
3. Choose the **Thermals** template.
4. Your new page appears under **Pages** in the sidebar.

![A Thermals page made from the Thermals template. The Pages sidebar section lists Dashboard and Thermals](images/pages-macos.png)

Click **Edit** on any page to customize rows, tiles, and widget faces (see [Pages and Edit Mode](Pages-and-Edit-Mode)).

## Next Steps

- [Themes](Themes): Browse all 23 built-in presets or create your own.
- [Processes](Processes): Sort, filter, inspect, and safely control running processes.
- [CLI and TUI](CLI-and-TUI): Run `nexus` from your terminal or export Prometheus metrics.
- [Keyboard Shortcuts](Keyboard-Shortcuts): Press `Cmd+K` (`Ctrl+K` on Windows and Linux) to open the command palette.
