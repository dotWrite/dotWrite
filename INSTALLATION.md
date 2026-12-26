# Install DotWrite on Apple Silicon

**Community Beta v0.2.0** is an experimental macOS build. In **Apple menu → About This Mac**, check that the chip is Apple Silicon. Intel Macs and Windows are outside this release.

## Before installing

If you used an internal build, open it first and choose **File → Save As** for each important draft. The Community Beta has its own local workspace. Open the saved `.write` files in the new app.

## Download and check the installer

1. From the [official v0.2.0 release](https://github.com/dotWrite/dotWrite/releases/tag/v0.2.0), download the [macOS DMG](https://github.com/dotWrite/dotWrite/releases/download/v0.2.0/DotWrite-0.2.0-macos-arm64.dmg) and [SHA256SUMS.txt](https://github.com/dotWrite/dotWrite/releases/download/v0.2.0/SHA256SUMS.txt) into the same folder. GitHub’s automatic archives contain community documentation only.
2. Open Terminal in the download folder. Run `shasum -a 256 -c SHA256SUMS.txt`. Expect `DotWrite-0.2.0-macos-arm64.dmg: OK`.
3. Stop if the check fails. A matching checksum confirms that the file matches the listed bytes. It cannot establish the publisher’s identity.

Expected DMG SHA-256

```text
5d05555ec0cecb030a9497d4b1cbf41f1d17c0109c8be44dc779b74b68ecc7a2
```

## First launch

Open the DMG, drag **DotWrite** into **Applications**, eject the image and launch DotWrite from Applications.

**macOS may block the app.** The DMG and app are ad hoc signed. They have no Apple Developer ID signature or Apple notarization. Gatekeeper can report an unverified developer. Only if you trust this download and verified its integrity, consult [Apple’s guidance](https://support.apple.com/en-us/102445) for the per-app **System Settings → Privacy & Security → Open Anyway** option after a blocked launch. Keep security protections enabled. Never override a malware, damage or tampering warning.

## Everyday use

Drafts save on this device. Use **File → Save As** to keep a portable copy with attachments. Use **Save** to write edits back to a linked file. Edit each linked file in one window at a time. Keep independent backups of important work.

Get updates manually from [Releases](https://github.com/dotWrite/dotWrite/releases). Windows remains on hold until the installer passes native testing. The test installer is unsigned and may trigger [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) or be blocked by device policy.
