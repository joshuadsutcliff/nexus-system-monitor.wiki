# Installation

Download Nexus System Monitor from the [latest release](https://github.com/joshuadsutcliff/nexus-system-monitor/releases/latest). This page lists the 0.10.0 file names. To build the app yourself, see [Build from Source](Build-from-Source).

## Files by platform

| Platform | App | Portable | CLI only |
| :--- | :--- | :--- | :--- |
| macOS, Apple Silicon | `NexusMonitor-MacOS-0.10.0.dmg` | `NexusMonitor-MacOS-Portable-0.10.0.tar.gz` | `NexusCLI-MacOS-0.10.0.tar.gz` |
| macOS, Intel | `NexusMonitor-MacOS-Intel-0.10.0.dmg` | `NexusMonitor-MacOS-Intel-Portable-0.10.0.tar.gz` | `NexusCLI-MacOS-Intel-0.10.0.tar.gz` |
| Windows x64 | `NexusMonitor-Windows-Installer-0.10.0.exe` | `NexusMonitor-Windows-Portable-0.10.0.zip` | `NexusCLI-Windows-0.10.0.zip` |
| Windows ARM64 | `NexusMonitor-Windows-ARM-Installer-0.10.0.exe` | `NexusMonitor-Windows-ARM-Portable-0.10.0.zip` | `NexusCLI-Windows-ARM-0.10.0.zip` |
| Linux x64 | `NexusMonitor-Linux-0.10.0.AppImage`, `NexusMonitor-Linux-0.10.0.deb` | `NexusMonitor-Linux-Portable-0.10.0.tar.gz` | `NexusCLI-Linux-0.10.0.tar.gz` |
| Linux ARM64 | none | `NexusMonitor-Linux-ARM-Portable-0.10.0.tar.gz` | `NexusCLI-Linux-ARM-0.10.0.tar.gz` |

## macOS

The app is signed with a Developer ID and notarized by Apple. Open the DMG and drag the app to Applications.

Requirement: macOS 13.0 or later, on Apple Silicon or Intel.

The `nexus` command line tool is inside the app. After a DMG install, the binary is at `/Applications/Nexus System Monitor.app/Contents/MacOS/nexus`. To type it as `nexus`, add that folder to your `PATH` or use a NexusCLI archive. See [CLI and TUI](CLI-and-TUI).

## Windows

The installers are not code-signed. Windows SmartScreen shows a warning when you run one. Click **More info**, then **Run anyway**.

Each Windows installer and portable zip has a minisign `.minisig` signature file in the release. See [Updates and Signatures](Updates-and-Signatures).

Requirement: Windows 10 version 1809 (build 17763) or later, x64 or ARM64.

## Linux

AppImage: run `chmod +x NexusMonitor-Linux-0.10.0.AppImage` and then start it.

Debian or Ubuntu: run `sudo apt install ./NexusMonitor-Linux-0.10.0.deb`.

The `.deb` depends on `libc6`, `libx11-6`, `libxkbcommon0`, `libxkbcommon-x11-0`, `libwayland-client0` and `libvulkan1`.

There is no AppImage or `.deb` for Linux ARM64. Use the portable archive.

## Permissions

Some sensors need a permission. Nexus then shows a card that names the permission and links to the right settings page. Examples are Full Disk Access and Location Services (for Wi-Fi names) on macOS. Wi-Fi network names on macOS stay hidden until you grant Location Services.

## Known limits

- The Windows installers are not code-signed. Expect a SmartScreen warning.
- The Linux and Windows builds of 0.10.0 were not hand-tested on hardware. The release workflow builds and packages them. Please [report problems](https://github.com/joshuadsutcliff/nexus-system-monitor/issues).
