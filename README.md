# DotWrite v0.2.0 Community Beta

**.write** · Just write.

DotWrite is a lightweight, local-first rich-text editor. Write and format notes, edit tables, add code blocks, paste images and attach files. Drafts save on your device. Use **File → Save As** to keep a portable `.write` file with its attachments.

This is an experimental build for **Apple Silicon Macs**. Keep separate copies of important work and edit each file in one window at a time. If you used an internal build, save your drafts as `.write` files before replacing it. Internal drafts do not appear automatically in the Community Beta.

## Install on macOS

1. Open **Releases** in the distribution repository. Under **v0.2.0 → Assets**, download `DotWrite-0.2.0-macos-arm64.dmg` and `SHA256SUMS.txt` to the same folder. GitHub's source archives contain distribution documents only.
2. In Terminal, change to that folder and run `shasum -a 256 -c SHA256SUMS.txt`. Stop if verification fails. A matching checksum confirms the file matches the listed bytes. It cannot verify the publisher.
3. Open the DMG, drag **DotWrite** to **Applications**, eject the image and open DotWrite.

**Before first launch** — This build uses an ad hoc signature. It has no Apple Developer ID signature or Apple notarization. Gatekeeper may block it or say the developer cannot be verified. Only proceed if you trust the download and have checked the file. After a blocked launch, macOS may offer **System Settings → Privacy & Security → Open Anyway** for this app. Follow [Apple's guidance](https://support.apple.com/en-us/102445). Do not disable system protections or override a malware, damage or tampering warning.

## Availability

Updates are manual. Check **Releases** for new versions. This repository contains distribution documents only. The application source is private.

Windows is on hold pending native installation and editing tests. The Windows test installer is unsigned. [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) may show an unknown publisher or unrecognized app warning. Device policy or Smart App Control may block installation. Leave security controls enabled.
