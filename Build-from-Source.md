# Build from Source

The project is a Rust workspace. The license is MIT.

## Toolchain

`rust-toolchain.toml` pins the toolchain to Rust 1.100.0. It lists the components `rustfmt` and `clippy`. It lists these targets:

- `x86_64-pc-windows-msvc`
- `aarch64-pc-windows-msvc`
- `aarch64-apple-darwin`
- `x86_64-apple-darwin`

If `rustup` does not install the toolchain for you, run `rustup toolchain install 1.100.0`.

## Build

```bash
git clone https://github.com/joshuadsutcliff/nexus-system-monitor.git
cd nexus-system-monitor
cargo build --release -p nexus-ui --bin nexus-monitor -p nexus-cli --bin nexus
./target/release/nexus-monitor
```

The first command builds the GUI binary `nexus-monitor` and the command line binary `nexus`.

## Linux packages (Debian or Ubuntu)

Install these packages first. The release workflow uses this list.

```bash
sudo apt-get install -y build-essential pkg-config libxcb-render0-dev libxcb-shape0-dev \
    libxcb-xfixes0-dev libxcb-xkb-dev libxkbcommon-dev libxkbcommon-x11-dev libwayland-dev \
    libx11-dev libxcursor-dev libxrandr-dev libxi-dev libgl1-mesa-dev libvulkan-dev
```

## Packaging scripts

```bash
./scripts/bundle-macos.sh      # macOS .app bundle (ad-hoc signed) in target/release/bundle/
./scripts/package-linux.sh     # Linux portable AppDir and tarball
./scripts/package-windows.sh   # Windows build and package
```

A local `bundle-macos.sh` build is ad-hoc signed. It is not the Developer ID signed and notarized app from the release. See [Installation](Installation).

## Checks

CI runs these three commands.

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

The repository file [TESTING.md](https://github.com/joshuadsutcliff/nexus-system-monitor/blob/main/TESTING.md) has more CLI checks and the screenshot harness.

## Contribute

Bug reports and pull requests are welcome. Open an [issue](https://github.com/joshuadsutcliff/nexus-system-monitor/issues) with your platform, the Nexus version and the output of `nexus doctor`. Before you open a pull request, run the checks above.

## Credits

Nexus is built with egui, wgpu, winit, ratatui and minisign-verify. The KDE Breeze theme colors come from the published Breeze color scheme files (LGPL-2.0-or-later, KDE contributors).
