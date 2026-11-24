# CLI and TUI

The `nexus` command ships inside the macOS app and in the NexusCLI archives. See [Installation](Installation) for file names. After a DMG install on macOS, the binary is at `/Applications/Nexus System Monitor.app/Contents/MacOS/nexus`.

This page lists the commands and options from `nexus --help` and `nexus <command> --help` for version 0.10.0. For the keys of the GUI, see [Keyboard Shortcuts](Keyboard-Shortcuts).

```bash
nexus --help
nexus --version
```

## Commands

| Command | Alias | What it does |
| :--- | :--- | :--- |
| `dashboard` | `tui` | Opens the full-screen terminal dashboard (`ratatui` and `crossterm`) |
| `processes` | `ps` | Lists, filters, sorts or controls live OS processes with double ProcessKey safety |
| `services` | `svc` | Lists and controls OS services (`launchd`, `systemd` or SCM) |
| `startup` | | Lists startup LaunchAgents, LaunchDaemons and autostart items |
| `connections` | `netstat` | Lists active TCP4, TCP6, UDP4 and UDP6 sockets with ProcessKey attribution |
| `wireless` | `radar` | Scans Wi-Fi RF spectrum and the local LAN subnet |
| `health` | | Evaluates a composite health score, bottlenecks and top resource consumers |
| `alerts` | | Inspects or watches threshold alerts |
| `rules` | | Lists, checks or evaluates automation process rules |
| `settings` | | Reads or writes UserPreferences (`preferences.json`) |
| `prometheus` | `prom`, `serve-metrics` | Serves Prometheus `/metrics` or prints Grafana and Telegraf configs |
| `export` | | Exports telemetry history from SQLite (`telemetry.db`) to CSV or JSON |
| `disk` | | Disk analyzer, treemap, duplicate finder and disk snapshots |
| `snapshot` | `status` | Captures a live telemetry snapshot with provenance and quality |
| `diff` | | Captures two snapshots and prints ProcessKey-verified differences |
| `top` | | Prints top processes ranked by physical memory |
| `gaming-mode` | | Exercises Gaming Mode journal persistence and visual throttling |
| `disk-scan` | `disk-usage` | Quick disk scan that sorts files into 7 categories |
| `honesty` | `doctor` | Audits every metric state, provenance source, quality tier, coherence repairs, shaders and bundled skins |
| `trace` | | Records, verifies or inspects `.nexustrace` flight recorder captures |
| `benchmark` | | Runs the hardware benchmark and prints a NexusScore |
| `remote` | | Runs the Bonjour companion remote telemetry server with a ChaCha20-Poly1305 sealed wire |

## Options by command

Every command accepts `-h, --help`. `nexus` also accepts `-V, --version`.

### dashboard

- `--frames <FRAMES>`: frame limit for headless verification (`TestBackend`)

### processes

- `--filter <FILTER>`
- `--sort <SORT>`: `cpu`, `mem`, `pid` or `name`. Default `mem`.
- `-n, --limit <LIMIT>`: default 20
- `--kill <KILL>`
- `--terminate <TERMINATE>`
- `--nice <NICE>`
- `--dry-run`
- `--format <FORMAT>`: `table` or `json`. Default `table`.
- `--interval-ms <INTERVAL_MS>`: default 250

### services

- `--filter <FILTER>`
- `--running`
- `--stopped`
- `--start <START>`
- `--stop <STOP>`
- `--restart <RESTART>`
- `--dry-run`
- `--format <FORMAT>`: `table` or `json`

### startup

- `--filter <FILTER>`
- `--format <FORMAT>`: `table` or `json`

### connections

- `--protocol <PROTOCOL>`
- `--state <STATE>`
- `--filter <FILTER>`
- `--format <FORMAT>`: `table` or `json`

### wireless

- `--wifi-only`
- `--lan-only`
- `--subnet <SUBNET>`
- `--format <FORMAT>`: `table` or `json`

### health

- `--format <FORMAT>`: `table` or `json`
- `--interval-ms <INTERVAL_MS>`: default 250

### alerts

| Subcommand | What it does | Options |
| :--- | :--- | :--- |
| `list` | Lists configured alert thresholds and rules | `--format` (`table`, `json`) |
| `status` | Evaluates active alert rules against a live snapshot | none |
| `watch` | Watches live metrics and prints triggered alerts | `--interval-ms` (default 1000), `--count` (default 5) |

### rules

Options on `rules` itself: `--cpu-threshold <CPU_THRESHOLD>` (default 5) and `--pattern <PATTERN>` (default `*`).

| Subcommand | What it does | Options |
| :--- | :--- | :--- |
| `list` | Lists configured process rules from `preferences.json` | `--format` (`table`, `json`) |
| `status` | Shows rules engine and autobalance status against a live snapshot | none |
| `eval` | Evaluates an ad-hoc wildcard and CPU rule against a live snapshot | `--cpu-threshold` (default 5), `--pattern` (default `*`) |

### settings

| Subcommand | What it does |
| :--- | :--- |
| `show` | Displays all persistent UserPreferences as JSON |
| `get <KEY>` | Gets a single setting value by key |
| `set <KEY> <VALUE>` | Updates a single setting key and persists `preferences.json` |

### prometheus

- `--port <PORT>`: default 9182
- `--bind <BIND>`
- `--once`
- `--grafana`
- `--telegraf`

### export

- `--format <FORMAT>`: `csv` or `json`. Default `csv`.
- `--output <OUTPUT>`
- `--last <LAST>`: default `1h`

### disk

| Subcommand | What it does | Options |
| :--- | :--- | :--- |
| `scan [PATH]` | Scans a directory in parallel and sorts files into 7 categories | `--max-depth` (default 6), `--save`, `--label <LABEL>`, `--treemap`. `PATH` defaults to `.` |
| `snapshots list` | Lists saved SQLite disk snapshots | not checked |
| `snapshots delete` | Deletes a stored disk snapshot by ID | not checked |
| `diff <BASELINE_ID> <TARGET_ID>` | Diffs two saved disk snapshots | none |
| `duplicates [PATH]` | Finds exact SHA-256 duplicates with 2-pass hashing | `--max-depth` (default 6). `PATH` defaults to `.` |

### snapshot

- `--format <FORMAT>`: `table` or `json`
- `--interval-ms <INTERVAL_MS>`: default 250
- `--single-tick`

### diff

- `--interval-ms <INTERVAL_MS>`: default 500

### top

- `-n, --limit <LIMIT>`: default 15
- `--interval-ms <INTERVAL_MS>`: default 250

### gaming-mode

- `--journal-path <JOURNAL_PATH>`

### disk-scan

- `--path <PATH>`: default `.`
- `--max-depth <MAX_DEPTH>`: default 6

### honesty

- `--interval-ms <INTERVAL_MS>`: default 250

### trace

| Subcommand | What it does | Options |
| :--- | :--- | :--- |
| `record` | Records live snapshots into a `.nexustrace` file | `--seconds` (default 3), `--interval-ms` (default 250), `--output <OUTPUT>` |
| `verify <PATH>` | Runs JSON preflight and schema validation on a `.nexustrace` file | none |
| `inspect <PATH>` | Shows the header and a sample summary of a `.nexustrace` file | `--samples` (default 5) |

### benchmark

- `--suite <SUITE>`: `all`, `cpu`, `gpu`, `disk` or `internet`. Default `cpu`.
- `--duration-secs <DURATION_SECS>`: default 5
- `--format <FORMAT>`: `table` or `json`

### remote

- `--port <PORT>`: default 51843
- `--allow-cgnat`
- `--no-bonjour`
- `--duration-secs <DURATION_SECS>`

## Example commands

These examples come from the project README.

```bash
nexus tui
nexus status
nexus processes --sort cpu -n 20
nexus processes --terminate <PID> --dry-run
nexus services --running
nexus connections --protocol tcp4
nexus disk-usage --path . --max-depth 4
nexus disk duplicates .
nexus alerts status
nexus rules status
nexus benchmark --suite all --duration-secs 5
nexus trace record --seconds 5
nexus prometheus --port 9182
nexus remote --port 51843
nexus doctor
```

Include the output of `nexus doctor` when you open an [issue](https://github.com/joshuadsutcliff/nexus-system-monitor/issues).
