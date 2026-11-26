# Release verification checklist

Use a clean Windows test account or VM with disposable workspace data. Record actual results for each release; this is a checklist, not a statement that every test has passed.

- [ ] Verify installer product name, version and publisher; install on a supported 64-bit Windows system.
- [ ] Launch the desktop studio; verify prerequisite installation and the local OBS URL.
- [ ] Import a supported complete 20-slot ZIP and an individual ZIP; check slot assignments, assets and existing workspaces.
- [ ] Test visual effects and sound in OBS Studio at 1920 × 1080.
- [ ] Exercise click-to-run controls and in-app shortcuts.
- [ ] Minimize and close to tray, reopen, try a second instance, and choose Exit.
- [ ] Create and restore a full backup with disposable data; confirm restart and previous-data recovery.
- [ ] Confirm application licensing and required third-party notices before public distribution; review the rights to any included artwork and audio.
- [ ] Verify installer Authenticode status on Windows; sign if appropriate. Regenerate SHA256SUMS.txt and release notes after any binary change.
- [ ] Publish installer as a GitHub Release asset, not a tracked source file.
- [ ] Verify the published download checksum, website navigation and OBS guide on the public URLs.

## Verify a downloaded installer in PowerShell

```powershell
Get-FileHash -Algorithm SHA256 .\StimTakeYou-Setup-2.0.3.exe
Get-AuthenticodeSignature .\StimTakeYou-Setup-2.0.3.exe | Format-List Status,StatusMessage,SignerCertificate
```

Compare the SHA-256 result with the published checksum. The checksum is not a substitute for a valid digital signature or runtime testing.
