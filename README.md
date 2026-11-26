# StimTake You

**Your creativity. Your control.**

Free Windows creative overlay software for OBS Studio, recordings, presentations, gaming and creative projects. No subscription or streaming platform account required.

[Official website](https://tcdoverlord.github.io/StimTake-You/) · [Download releases](https://github.com/tcdoverlord/StimTake-You/releases) · [OBS setup guide](https://tcdoverlord.github.io/StimTake-You/obs-setup.html) · [Report an issue](https://github.com/tcdoverlord/StimTake-You/issues)

## Current version

**2.0.3 — Initial public release / ZIP import & backup update**

**[Download the Windows installer](https://github.com/tcdoverlord/StimTake-You/releases/latest)** from the release assets. Installer: `StimTakeYou-Setup-2.0.3.exe` (21.86 MB). Verify the download against [SHA-256 checksums](SHA256SUMS.txt). This repository contains the public website and documentation; application source and build files are not included.

## Features

- 20 configurable overlay slots per workspace; multiple persistent workspaces.
- Import supported portable deck ZIPs, single-overlay ZIPs, HTML, folders and media.
- Manual click-to-run controls, in-app shortcuts and simultaneous effects.
- A single local OBS Browser Source for all active overlays.
- Full ZIP backups and staged restoration on restart.
- Windows notification-area operation and duplicate-instance protection.

## Quick start

1. Install StimTake You on Windows 10 or 11 (64-bit).
2. Launch the app and import a trusted overlay into a slot.
3. In OBS Studio, add a Browser Source using `http://127.0.0.1:8796/obs.html`.
4. Set the source dimensions to 1920 × 1080; place it above your background sources.
5. Enable click-to-run mode and trigger a slot.

Read the [illustrated OBS guide](https://tcdoverlord.github.io/StimTake-You/obs-setup.html) for audio settings and troubleshooting. Close or minimize the application to keep the local service running in the notification area; choose Exit from the tray menu to stop it completely.

## Engineering portfolio

StimTake You demonstrates AI-assisted development, iterative debugging, native Windows integration, embedded web UI design, local HTTP services, file processing and versioned software distribution.

| Area | Implementation |
| --- | --- |
| Desktop backend | Rust, Tao, Wry / WebView2 |
| User interface | HTML, CSS, JavaScript |
| OBS integration | Local HTTP service on loopback |
| Persistence | JSON workspace state and local assets |
| Import and recovery | ZIP processing, validated staging and restoration |
| Windows integration | Notification-area controls, named mutex, Inno Setup |

See [technical architecture](docs/architecture.md), the [changelog](CHANGELOG.md), and the [release verification checklist](docs/release-checklist.md).

## Support

Please report reproducible issues using the repository issue templates. Include the app version, Windows version and steps to reproduce. Do not publish private paths, credentials, backup archives or other personal data.

## Distribution

This is the public distribution and documentation repository, not an open-source application repository. Free access does not by itself grant redistribution or modification rights. Third-party components remain subject to their applicable terms. Use only assets you have permission to use.

Developed by **Talented Creative Design — TCDOVERLORD**. Independent software; not affiliated with or endorsed by OBS Studio.

Copyright © 2026 Talented Creative Design.
