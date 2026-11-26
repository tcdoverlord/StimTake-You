# Technical architecture

StimTake You 2.0.3 is a standalone Windows application with a native Rust backend and an embedded web interface. This page documents the implementation at a high level without publishing private application source.

## Components

| Component | Responsibility |
| --- | --- |
| Rust backend | Workspace persistence, asset import, overlay state, local HTTP service |
| Tao / Wry / WebView2 | Desktop event loop and embedded application UI |
| HTML / CSS / JavaScript | Studio controls, editing and previews |
| Windows tray and named mutex | Background operation and duplicate-instance protection |
| Inno Setup | Windows installer and prerequisites |

```mermaid
flowchart LR
  UI[Desktop studio UI] --> Backend[Rust backend]
  Backend --> Data[Local workspace state and assets]
  Backend --> Server[Loopback HTTP service]
  Server --> OBS[OBS browser source]
  ZIP[Trusted ZIP or media] --> Backend
  Backend --> Backup[ZIP backup / staged restore]
```

## Local integration

- Browser Source: `http://127.0.0.1:8796/obs.html`.
- Recommended dimensions: 1920 × 1080.
- Install directory: `%LOCALAPPDATA%\StimTake You`.
- User data: `%LOCALAPPDATA%\Talented Creative Design\StimTake You\Data`.
- The app can hide to the notification area while the local service continues to run.
- The local URL is intended for OBS running on the same computer.

## Imports and backup

The portable deck importer recognizes supported `StimTakePortableDeck` v1 manifests and imports a complete deck into a new workspace. Single-overlay ZIPs can be imported into a selected slot. Archive checks include path validation, duplicate entry checks and size/count limits. System Windows PowerShell and .NET ZIP APIs handle archive processing.

Full restoration validates and stages the archive, exits the app and applies staged files on the next launch. A previous data folder is retained for recovery. Deck-only JSON backups do not contain all imported media. Import validation does not guarantee arbitrary HTML or media is safe or compatible.

## Development and verification

The project uses versioned Windows builds and an installer pipeline. Release acceptance should include installing on Windows, launching the local service, testing actual OBS rendering and audio, importing complete and individual ZIPs, verifying tray behavior and exercising backup/restore with disposable test data. Do not treat source inspection as a substitute for runtime validation.
