<p align="center"><img src="cmd/omniupdate/ui/icon.png" width="96" alt="OmniUpdate"></p>
<h1 align="center">OmniUpdate</h1>
<p align="center"><b>One window to find and fix everything that is out of date on a Windows PC:<br>drivers, programs, Windows, plugins, GitHub apps and Git repositories.</b></p>
<p align="center">Bilingual interface: English · Español</p>

<p align="center">
  <a href="https://github.com/CafeConFenix/OmniUpdate/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/CafeConFenix/OmniUpdate?label=latest%20release"></a>
  <img alt="Downloads" src="https://img.shields.io/github/downloads/CafeConFenix/OmniUpdate/total?label=downloads">
  <img alt="Stars" src="https://img.shields.io/github/stars/CafeConFenix/OmniUpdate?style=flat&label=stars">
</p>

<p align="center"><img src="docs/img/results-en.png" width="760" alt="OmniUpdate results screen"></p>

## See it in action

A quick look at the real Windows app, from opening it to choosing updates:

<p align="center"><b>1. Welcome</b><br><img src="docs/img/welcome-en.png" width="720" alt="OmniUpdate welcome screen"></p>

<p align="center"><b>2. Scan</b><br><img src="docs/img/scanning-en.png" width="720" alt="OmniUpdate scanning Windows for available updates"></p>

<p align="center"><b>3. Review and choose</b><br><img src="docs/img/results-en.png" width="720" alt="OmniUpdate results screen with updates to review"></p>

The interface is also available in Spanish; see the [Spanish screenshots](docs/img/).

## Why

Windows Update only covers a part of what a PC needs. OmniUpdate scans the whole machine, shows **only what is wrong** in a simple list, and lets you tick what you want (or press **Select all**) and install it. It does the downloading and installing by itself: you are never sent to a vendor website.

## What it checks

| Area | How |
|---|---|
| **Programs** | `winget` (parsed in a language-independent way, with a fallback to the official WinGet PowerShell module) |
| **Windows & Office** | Microsoft Update (not only Windows Update) |
| **Drivers** | Microsoft Update plus the **Microsoft Update Catalog**, searched per hardware ID, so drivers Windows Update skips are found |
| **Manufacturer** | Dell Command Update, Lenovo System Update and HP Image Assistant (installed automatically); **ASUS** drivers straight from ASUS's feed (SHA-256 and Authenticode checked). MSI has no safe silent channel, so MSI machines rely on Microsoft Update + the Catalog |
| **Plugins** | VS Code / VSCodium extensions, global npm packages, Chocolatey packages |
| **GitHub programs** | Detects installed programs whose website is on GitHub, and lets you watch any `owner/repo`; installs MSI, installers or portable zips from the latest release |
| **Git repositories** | Finds your local clones and fast-forwards them with `git pull --ff-only` (never merges, never touches local changes) |
| **Missing components** | Devices with no driver get one searched automatically; Visual C++ runtimes, .NET Desktop Runtime and WebView2 are offered when absent. **Install what is missing** does it in one click |

Everything runs without windows or prompts, a restore point is created before drivers or system updates, and the app tells you when a restart is needed.

## Install

1. **[Download the installer](https://github.com/CafeConFenix/OmniUpdate/releases/latest/download/OmniUpdate-Setup.exe)** (`OmniUpdate-Setup.exe`). Prefer a portable copy? [Download `OmniUpdate.exe`](https://github.com/CafeConFenix/OmniUpdate/releases/latest/download/OmniUpdate.exe). Both links always point to the latest release.
2. Double-click the installer. It asks for administrator permission, installs to *Program Files*, and creates the Start-menu and desktop shortcuts. Older "Actualizador PC" versions are removed. The portable version runs without installation.
3. Open **OmniUpdate**, press **Check for updates**, tick what you want and press **Update selected**.

Requirements: Windows 10 (1809+) or Windows 11, internet access. Uninstall from *Settings → Apps*.

> **Windows SmartScreen** may show “Windows protected your PC” for a new, small program. Check the download as described below, then choose *More info → Run anyway*.

### Verify your download

Every release publishes `SHA256SUMS.txt` and a build-provenance attestation that proves the files were built by this repository's GitHub Actions workflow.

```powershell
Get-FileHash .\OmniUpdate-Setup.exe -Algorithm SHA256        # must match SHA256SUMS.txt
gh attestation verify .\OmniUpdate-Setup.exe --repo CafeConFenix/OmniUpdate   # needs the GitHub CLI
```

## Language

OmniUpdate starts in your Windows language (Spanish or English). Switch any time with the **ES / EN** buttons, with no rescan.

## Build from source

Needs [Go](https://go.dev/dl/) 1.26+ (the version declared in `go.mod`). The build cross-compiles, so it works from Windows, Linux or macOS:

```bash
./build.sh 1.2.1        # → dist/OmniUpdate.exe and dist/OmniUpdate-Setup.exe
make vet test           # gofmt, go vet and unit tests (any OS)
make demo               # UI with sample data, no changes to your system
```

The installer is a single self-contained executable that embeds the app. Both `.exe` files carry the app icon, version info and manifest (generated by `tools/mkres`, no external tools needed).

## Project layout

```
cmd/omniupdate/         the app: scanner, installers, local web server, embedded UI (ui/)
cmd/omniupdate-setup/   the single-file installer
internal/sys/           Windows helpers (elevation, single instance, processes)
tools/genicon/          generates the icon (PNG + multi-size ICO)
tools/mkres/            generates the Windows resource file (.syso)
tools/sign.sh           optional Authenticode signing used by build.sh
docs/                   architecture notes and screenshots
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the pieces fit together.

## Troubleshooting

- **The window is empty:** OmniUpdate now falls back to your default browser after 15 seconds. If you still see nothing, send the file `%LOCALAPPDATA%\OmniUpdate\omniupdate.log` in an issue.
- **Anything else:** use **Copy technical report** at the bottom of the app.

## Honest limitations

- Developed and unit-tested on Linux (cross-compiled, `go vet` for Windows); it has not been verified on every Windows version or PC model. If something fails, use **Copy technical report** and open an issue.
- ASUS support depends on ASUS's public feed and may not resolve every non-ROG model.
- Drivers and BIOS updates always carry some risk; that is why a restore point is created first.

## Contributing & security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Licensed under the [MIT License](LICENSE).
