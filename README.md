# Kibi desktop downloads

Download Kibi for macOS, Windows or Debian Linux from [Releases](https://github.com/KuraAI/kibi-updates/releases). Each release lists its supported operating systems and architectures. Versions labeled **Pre-release** are preview builds.

## Linux amd64 baseline · 2026-12-15

The [Linux amd64 QA baseline](https://github.com/KuraAI/kibi-updates/releases/tag/linux-amd64-baseline-20261215-717c42572cf2) is `0.1.0-dev.0+717c42572cf2`. This unsigned preview is available for manual installation. Download the baseline ZIP and `SHA256SUMS.txt` from the release page.

Quit Kibi, verify the ZIP and extract it into a separate folder. In that folder, run the following commands. Continue only if both files pass verification.

```sh
sha256sum -c SHA256SUMS
sudo /usr/bin/python3 -I install-and-register.py
```

The script installs the DEB and registers it for future incremental updates. Installing the DEB alone skips registration.

## Other downloads

For [macOS arm64 and Windows x64](https://github.com/KuraAI/kibi-updates/releases/tag/v0.1.0-dev.0.20261209), choose the DMG or EXE installer. Desktop versions that support online updates can check for the next compatible release in **Settings → About**. You can also import a compatible `.kibi-update` file manually.

This repository contains distribution information. Installers, update packages and signed update manifests are published as release assets.
