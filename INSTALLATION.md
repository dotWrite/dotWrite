# Install DotWrite on Mac or Windows

**Community Beta v0.2.0** is available for Apple Silicon Macs and Windows x64 PCs. Check your chip in **Apple menu → About This Mac** or your system type in **Settings → System → About** on Windows.

## Before installing

If you used an internal build, open it first and choose **File → Save As** for each important draft. The Community Beta has its own local workspace. Open the saved `.write` files in the new app.

Download only from the [official v0.2.0 release](https://github.com/dotWrite/dotWrite/releases/tag/v0.2.0). GitHub’s automatic archives contain community documentation only. A matching SHA-256 checksum confirms the downloaded bytes match the release. It cannot establish who published the file. **Stop if the checksum differs.** Keep security protections enabled and respect device policies. Never override a malware, damage or tampering warning.

## macOS · Apple Silicon

1. Download the [Mac DMG](https://github.com/dotWrite/dotWrite/releases/download/v0.2.0/DotWrite-0.2.0-macos-arm64.dmg) and [SHA256SUMS.txt](https://github.com/dotWrite/dotWrite/releases/download/v0.2.0/SHA256SUMS.txt) into the same folder.
2. Open Terminal in that folder. Run `shasum -a 256 -c SHA256SUMS.txt` and check for `DotWrite-0.2.0-macos-arm64.dmg: OK`.
3. Open the DMG, drag **DotWrite** to **Applications**, eject the disk image and launch DotWrite from Applications.

**Gatekeeper may block first launch.** The DMG and app are ad hoc signed. They have no Apple Developer ID signature or Apple notarization. macOS may report an unverified developer. If you trust the download and verified its integrity, consult [Apple’s guidance](https://support.apple.com/en-us/102445) for the per-app **System Settings → Privacy & Security → Open Anyway** option.

Mac DMG SHA-256

```text
5d05555ec0cecb030a9497d4b1cbf41f1d17c0109c8be44dc779b74b68ecc7a2
```

## Windows · x64

1. Download the [Windows EXE](https://github.com/dotWrite/dotWrite/releases/download/v0.2.0/DotWrite-0.2.0-windows-x64-setup.exe) and [Windows checksum](https://github.com/dotWrite/dotWrite/releases/download/v0.2.0/SHA256SUMS-windows-x64.txt).
2. Open PowerShell in the download folder. Run the command below and compare the full hash with the checksum file. Letter case does not matter.

   ```powershell
   (Get-FileHash .\DotWrite-0.2.0-windows-x64-setup.exe -Algorithm SHA256).Hash
   ```

3. If the hash matches and you trust the download, run the EXE and follow the installer. Setup may need an internet connection to install Microsoft Edge WebView2.

**Windows may warn about the publisher.** The installer and app are unsigned. A security warning appeared during manual testing. [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) may say “Windows protected your PC” or flag an unrecognized app. Windows can also display “Unknown publisher.” A managed device may block installation. If you are unsure, cancel setup and contact your administrator.

Windows EXE SHA-256

```text
f5de8afd847634f3ec564167930184db390193b898a6a8e98b36c0db93d46035
```

## Everyday use

Drafts save on this device. Use **File → Save As** to keep a portable copy with attachments. Use **Save** to write edits back to a linked file. Edit each linked file in one window at a time. Keep independent backups of important work.

Get updates manually from [Releases](https://github.com/dotWrite/dotWrite/releases).
