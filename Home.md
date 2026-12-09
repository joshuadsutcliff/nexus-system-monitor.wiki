# Nexus System Monitor

**Nexus System Monitor** is a native Rust system monitor, process manager, and customizable dashboard builder for macOS, Windows, and Linux. This wiki covers **v0.10.0**.

![The Dashboard on macOS: three VFD meters, a health summary, and the Processor, Memory, Graphics and Silicon Power, and Storage and Network cards](images/dashboard-macos.png)

## Core Capabilities

- **Composable Dashboards:** Build pages from rows and tiles using 14 specialized widget faces. Start from built-in templates and share custom layouts as `.nexuspage` files.
- **Honest Telemetry:** Every reading carries a state, a quality tier, and a source ID. When a sensor lacks permission or hardware support, Nexus reports that state explicitly instead of fabricating zeros.
- **Safe Process Control:** Nexus identifies every process by `(PID, start_time)` and re-verifies that identity before sending signals or changing priority.
- **Native Cross-Platform Collectors:** Dedicated OS collectors run directly on macOS, Windows, and Linux with zero Electron overhead.
- **Desktop + Terminal:** The `nexus` CLI delivers one-shot snapshots, process control, a full-screen TUI dashboard, and a Prometheus metrics endpoint.

## Documentation Map

| Area | Pages |
| :--- | :--- |
| **Start Here** | [Installation](Installation) · [Getting Started](Getting-Started) · [Dashboard and Views](Dashboard-and-Views) |
| **Using Nexus** | [Pages and Edit Mode](Pages-and-Edit-Mode) · [Live Graphs and Meters](Live-Graphs-and-Meters) · [Processes](Processes) · [Pop-outs and Skins](Pop-outs-and-Skins) |
| **Customization** | [Themes](Themes) · [Settings](Settings) · [Keyboard Shortcuts](Keyboard-Shortcuts) |
| **Terminal & Updates** | [CLI and TUI](CLI-and-TUI) · [Updates and Signatures](Updates-and-Signatures) |
| **Reference** | [Build from Source](Build-from-Source) · [Troubleshooting and FAQ](Troubleshooting-and-FAQ) · [Known Limits](Known-Limits) · [Changelog](Changelog) |

## Quick Links

- **Source Code:** <https://github.com/joshuadsutcliff/nexus-system-monitor>
- **Latest Releases:** <https://github.com/joshuadsutcliff/nexus-system-monitor/releases>
- **Issue Tracker:** <https://github.com/joshuadsutcliff/nexus-system-monitor/issues>
