# Changelog

This page summarizes recent releases. The full list is in [CHANGELOG.md](https://github.com/joshuadsutcliff/nexus-system-monitor/blob/main/CHANGELOG.md).

## 0.10.0 (2026-11-23)

- The Dashboard is now a page. A page has rows, columns, sections and tiles. The old dashboard layout moves to a page on first start.
- Each tile picks a face from a registry. The registry includes a real gauge face.
- Edit mode has Save, Discard, Add Row, Add Title and Configure Page.
- The tile drawer finds sensors with patterns. Each sensor can have its own color.
- The sidebar has a Pages section. You can add pages from templates.
- You can export a page to a `.nexuspage` file and import it back. Import checks the file first.
- A Density setting offers Comfortable and Compact.
- The top-5 process row buttons are removed from the Dashboard.
- A tile with a missing sensor shows Missing sensor. It no longer falls back to CPU.
- A VFD row no longer overflows a narrow tile.
- This release includes 0.9.2, which was never published.

## 0.9.x

- 0.9.2 (not published, included in 0.10.0): one Edit toggle on the Dashboard, a KDE Breeze theme preset, a new process table header with a header menu, column catalog and Show filter, dialogs for Send Signal, priority and affinity, keyboard control of the process table, a List/Tree toggle, a CPU history column and a details pane.
- 0.9.1: NVIDIA GPU sensors on Linux through `nvidia-smi`. CPU temperature from k10temp Tdie/Tctl or coretemp. Per-disk used percent. A fix for the Linux Suspend/Resume signal. The TUI header shows the real version. Updater hardening.
- 0.9.0: the in-app updater and the signed update feed. See [Updates and Signatures](Updates-and-Signatures).

## 0.8.x

- 0.8.3: faster graphs and smooth real-time scrolling on every data tab. Redraws are capped and run slower when the window is unfocused. A fix for a Windows startup crash when another app's `dxcompiler.dll` is on PATH.
- 0.8.2: clickable column headers in Processes and Installed Apps, with a sort marker. Process CPU% is divided by the logical core count. Lower memory use on Windows.
- 0.8.1: lower idle CPU and memory on Windows and Linux. Native GPU, disk and network sensors on Windows. Thermal sensors, clocks and package power on Windows and Linux. Platform-aware wording in the UI.
- 0.8.0: a rewrite in Rust. A GUI with 18 views and a terminal dashboard. The honesty and provenance engine. PID-reuse-safe process control. The companion remote server.
