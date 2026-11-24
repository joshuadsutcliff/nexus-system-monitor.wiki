# Nexus System Monitor

Nexus System Monitor is a native system monitor, process manager and dashboard builder for macOS, Windows and Linux. It is written in Rust. This wiki covers version 0.10.0.

![The Dashboard on macOS: three VFD meters, a health summary, and the Processor, Memory, Graphics and Silicon Power, and Storage and Network cards](images/dashboard-macos.png)

## What Nexus does

- **You build the dashboard.** The Dashboard is a page made of rows and tiles. Each tile uses one of 14 faces. You can add pages from templates and share them as `.nexuspage` files.
- **Each reading names its source.** A metric carries a state, a quality tier and a source ID. When a sensor needs a permission or has no data yet, Nexus shows that and does not show a zero.
- **Process actions check the process first.** Nexus identifies a process by its PID and its start time. It checks that key twice before it sends a signal or changes priority.
- **One app for three desktops.** Nexus has native collectors for macOS, Windows and Linux.
- **GUI and terminal.** The `nexus` command gives snapshots, process control, a full-screen terminal dashboard and a Prometheus endpoint.

## Start here

1. [Installation](Installation): download the right file for your platform.
2. [Getting Started](Getting-Started): first launch, permissions and a first task.
3. [Dashboard and Views](Dashboard-and-Views): the 18 sidebar views.

## Use the app

- [Pages and Edit Mode](Pages-and-Edit-Mode): build pages from rows, tiles and templates.
- [Live Graphs and Meters](Live-Graphs-and-Meters): real-time graphs and VFD meters.
- [Processes](Processes): sort, filter and act on processes.
- [Pop-outs and Skins](Pop-outs-and-Skins): small monitor windows with 5 skins.
- [Themes](Themes): the 23 theme presets and custom presets.
- [Settings](Settings): display, density, alerts and the companion remote server.
- [Keyboard Shortcuts](Keyboard-Shortcuts)

## Terminal and updates

- [CLI and TUI](CLI-and-TUI): the `nexus` command.
- [Updates and Signatures](Updates-and-Signatures): the in-app updater and the signed feed.

## Reference

- [Build from Source](Build-from-Source)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [Known Limits](Known-Limits)
- [Changelog](Changelog)

## Links

- Source code: <https://github.com/joshuadsutcliff/nexus-system-monitor>
- Releases: <https://github.com/joshuadsutcliff/nexus-system-monitor/releases>
- Issues: <https://github.com/joshuadsutcliff/nexus-system-monitor/issues>
