# Dashboard and Views

The sidebar has 18 views in four sections. When you add pages, a **Pages** section appears above them. See [Pages and Edit Mode](Pages-and-Edit-Mode).

## The Dashboard

The Dashboard is the first view. In 0.10.0 it is a page, so you can edit it like any other page. On macOS the default Dashboard has three VFD meters, a health summary, and cards for Processor, Memory, Graphics and Silicon Power, and Storage and Network. Each card has a **View Details** button.

![The Dashboard on macOS: three VFD meters, a health summary, and the Processor, Memory, Graphics and Silicon Power, and Storage and Network cards](images/dashboard-macos.png)

## The 18 views

| Section | View | What it shows |
| :--- | :--- | :--- |
| Overview | Dashboard | Your Dashboard page |
| Overview | Performance | CPU, per-core, memory and I/O curves |
| Overview | System Info | Hardware profile, subsystem health, memory composition and trends |
| Apps & Processes | Processes | The process table. See [Processes](Processes) |
| Apps & Processes | Installed Apps | Installed applications, with sortable columns |
| Apps & Processes | Services | OS services (launchd, systemd or Windows SCM) |
| Apps & Processes | Startup Apps | Login items and startup agents |
| Apps & Processes | Users | User sessions and logged-in sessions |
| Storage & Network | Disk Space | Directory tree scan and category breakdown |
| Storage & Network | Connections | Live TCP and UDP sockets, owning processes and per-socket traffic rates |
| Storage & Network | Wireless & LAN Radar | Wi-Fi scan and LAN devices |
| Hardware & Pro Tools | Apple Silicon | CPU clusters, GPU, power and temperatures. Named **SoC & Thermals** on Windows and Linux |
| Hardware & Pro Tools | Power & Freq | Power rails, clocks and energy profiles |
| Hardware & Pro Tools | Drivers | Kernel extensions and system drivers |
| Hardware & Pro Tools | Flight Recorder | Record and compare telemetry snapshots, or replay `.nexustrace` captures |
| Hardware & Pro Tools | Benchmarks | CPU, GPU, disk and internet suites |
| Hardware & Pro Tools | Honesty & Provenance | The state, quality tier and source of each sensor |
| Hardware & Pro Tools | Settings | See [Settings](Settings) |

## Performance

The Performance view shows total, user and system CPU curves, per-core activity for Efficiency and Performance cores, and memory and swap pressure.

![The Performance view on macOS: the Processor Load graph with total, user and system lines, ten per-core cards, and the Unified Memory and Swap Pressure card](images/performance-macos.png)

## Apple Silicon

On a Mac this view shows the Efficiency and Performance clusters, the Apple GPU, the Neural Engine, the Media Engine blocks and the AppleSMC thermal sensors. On Windows and Linux the same view is called **SoC & Thermals**.

![The Apple Silicon view on macOS: Efficiency Cluster, Performance Cluster, Apple GPU, Neural Engine, Media Engine Blocks and Thermal Sensors cards](images/apple-silicon-macos.png)

## Benchmarks

The Benchmarks view runs CPU, GPU, disk and internet suites, or all four. It shows a composite score against a reference baseline of 100 and a list of recent runs.

![The Benchmarks view on macOS: the Composite NexusScore, four run buttons plus Run All 4 Suites, result cards for Processor, Graphics, Storage and Network, and the Recent Benchmark History](images/benchmarks-macos.png)

## Honesty & Provenance

This view lists each sensor with its reading, its value state, its quality tier and its collector source. It also holds the permission cards. See [Getting Started](Getting-Started#permissions).

![The Honesty and Provenance view on macOS: the coherence summary, the permission guide and the Audited Sensor Provenance Matrix](images/honesty-macos.png)

## Drivers

On macOS the Drivers view lists loaded kernel extensions and DriverKit extensions, with counts, SIP state and a search box.

![The Drivers view on macOS: totals for extensions, Apple system kexts, third-party and DriverKit, and SIP-protected items, above a searchable table](images/drivers-macos.png)
