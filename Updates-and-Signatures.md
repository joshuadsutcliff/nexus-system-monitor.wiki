# Updates and Signatures

## In-app updater

Version 0.9.0 added an in-app updater. Nexus can check for, download and install updates from inside the app. Use **Check for Updates...**.

## Signed feed

The update feed is signed with minisign. The app checks the signature of the feed and of the download before it installs anything.

Each release has these update assets:

- `latest.json`, the feed
- `latest.json.minisig`, the signature of the feed

Each Windows installer, Windows portable zip, Linux AppImage and portable tarball, and macOS portable tarball also has a `.minisig` file. The macOS DMG and the Linux `.deb` have none. Example for 0.10.0: `NexusMonitor-Windows-Installer-0.10.0.exe.minisig`.

## Portable builds

Portable updates replace only the files that Nexus shipped (0.9.1).

## Release checks

The release workflow stops when a signing or feed check fails (0.9.0).

## Platform signing

| Platform | Signing |
| :--- | :--- |
| macOS | Developer ID signed and notarized by Apple |
| Windows | Not code-signed. SmartScreen shows a warning. |

The `.minisig` files are minisign signatures. They are separate from the platform code signing in the table.

See [Installation](Installation) for download steps and [Changelog](Changelog) for the release history.
