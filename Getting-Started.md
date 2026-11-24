# Getting Started

This page covers the first launch, the permissions some sensors need, and a first task. To download and install Nexus, see [Installation](Installation).

## First launch

Nexus opens on the **Dashboard**. The sidebar lists the views in four sections: Overview, Apps & Processes, Storage & Network, and Hardware & Pro Tools. See [Dashboard and Views](Dashboard-and-Views).

If you used an earlier version, the first start of 0.10.0 moves your old dashboard layout to a page. A tile whose sensor is gone shows **Missing sensor**. It does not fall back to CPU.

Nexus keeps its settings in `preferences.json` and its pages in a `pages` folder next to that file. The default folder is:

| Platform | Folder |
| :--- | :--- |
| macOS | `~/Library/Application Support/NexusSystemMonitor` |
| Linux | `$XDG_DATA_HOME/NexusSystemMonitor` or `~/.local/share/NexusSystemMonitor` |
| Windows | `%APPDATA%\NexusSystemMonitor` or `%LOCALAPPDATA%\NexusSystemMonitor` |

## Permissions

Some sensors need a permission. When one is missing, Nexus shows a card that names the permission and links to the right settings page. Without the permission, Nexus marks the sensor as unavailable and shows no value.

On macOS the two main examples are:

- **Full Disk Access.** Disk Space needs it to measure protected folders such as `~/Library/Containers`.
- **Location Services.** macOS hides Wi-Fi network names until you grant it.

The **Honesty & Provenance** view collects these cards in one list. Each card has a button that opens the right System Settings page.

![The Honesty and Provenance view on macOS. The Permissions and Feature Unlock Guide lists Full Disk Access, App Management, Location Services, Login Items and Extensions, and Root Daemons and Kernel Sockets, each with a button](images/honesty-macos.png)

## A first task: add a Thermals page

1. Open the page menu (the **...** button at the top right of a page, or right-click a page in the sidebar).
2. Click **Add Page...**.
3. Pick the **Thermals** template.
4. The new page appears in the **Pages** section of the sidebar.

![A Thermals page made from the Thermals template. The Pages sidebar section lists Dashboard and Thermals](images/pages-macos.png)

To change the page, click **Edit**. See [Pages and Edit Mode](Pages-and-Edit-Mode).

## Next steps

- [Themes](Themes): pick one of the 23 presets.
- [Processes](Processes): sort and act on running processes.
- [CLI and TUI](CLI-and-TUI): use the `nexus` command in a terminal.
- [Keyboard Shortcuts](Keyboard-Shortcuts): press Cmd+K (Ctrl+K on Windows and Linux) for the command palette.
