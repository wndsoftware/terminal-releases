# WND Terminal: Native 3270, 5250, and VT Mainframe Terminal Emulator

Public desktop installer downloads and SHA-256 verification checksums for **[WND Terminal](https://wndsoftware.com/product)** by [WND Software](https://wndsoftware.com).

WND Terminal is a native, post-quantum TLS 1.3 terminal emulator for **IBM Z mainframes (3270 / TN3270E)**, **IBM i / AS/400 (5250 / TN5250)**, **UNIX and Linux hosts (VT100-VT525 / SSH)**, **Unisys (T27 / UTS)**, **HP 3000**, **HPE NonStop 6530**, and **airline ALC / MATIP**. It runs natively on Windows, macOS (Apple Silicon and Intel), and Linux, with zero Java dependency.

## Direct Downloads (Latest Release)

Download the latest installers directly from [GitHub Releases](https://github.com/wndsoftware/terminal-releases/releases/latest):

| Platform | Installer | Install / Notes |
| --- | --- | --- |
| **Windows (IT / All Users)** | `WND-Terminal-Windows.msi` | Publisher-signed by WND Software LLC. Silent install: `msiexec /i WND-Terminal-Windows.msi /qn` |
| **Windows (Per-User)** | `WND-Terminal-Windows-setup.exe` | Publisher-signed. Installs without administrator rights. |
| **macOS (Apple Silicon & Intel)** | `WND-Terminal-Mac.dmg` | Universal native app for macOS 11 (Big Sur) or later. |
| **Linux (Ubuntu / Debian)** | `WND-Terminal-Linux-x64.deb` / `arm64.deb` | Tested on Ubuntu 22.04, Ubuntu 24.04, and Debian 12. |
| **Linux (Fedora / RPM)** | `WND-Terminal-Linux-x64.rpm` / `arm64.rpm` | Standard RPM package for `dnf`. |
| **Checksums** | `SHA256SUMS.txt` | Verify every installer before deployment. |

### Install via Package Managers

- **macOS (Homebrew):**
  ```bash
  brew install --cask wndsoftware/tap/wnd-terminal
  ```
- **Windows (Winget):** Submitted to `microsoft/winget-pkgs` as `WNDSoftware.WNDTerminal` ([PR #503625](https://github.com/microsoft/winget-pkgs/pull/503625)).

## Licensing

Every desktop installer is public. A license key is required to connect to a host:

- **[WND Terminal Personal Free](https://wndsoftware.com/free):** Free forever for personal, non-commercial use on your own unmanaged PC, Mac, or Linux machine.
- **[30-Day Team Trial](https://wndsoftware.com/try):** Evaluate WND Terminal on your own IBM Z, IBM i, or UNIX hosts.
- **[Commercial & Enterprise Pricing](https://wndsoftware.com/pricing):** Transparent pricing at $75/user/year with volume tiers, enterprise MDM/GPO management, and direct engineering support.

## Migrating from Legacy 3270 and 5250 Terminal Emulators

WND Terminal imports existing session profiles, keyboard maps, color schemes, and legacy macros directly from end-of-life and limited-support terminal emulators, including **TN3270 Plus (EOL)** and legacy Rocket Software and IBM emulators:

- [Switch from Rocket BlueZone](https://wndsoftware.com/compare-bluezone)
- [Switch from Attachmate Extra!](https://wndsoftware.com/compare-extra)
- [Switch from Micro Focus / Rocket Reflection Desktop](https://wndsoftware.com/compare-reflection)
- [Switch from Micro Focus / Rocket Rumba](https://wndsoftware.com/compare-rumba)
- [Switch from IBM Personal Communications (PCOMM)](https://wndsoftware.com/compare-pcomm)
- [Switch from IBM i Access Client Solutions (ACS)](https://wndsoftware.com/compare-acs)
- [Switch from Ericom PowerTerm](https://wndsoftware.com/compare-powerterm)
- [Switch from InfoConnect](https://wndsoftware.com/compare-infoconnect)
- [Switch from OpenText HostExplorer](https://wndsoftware.com/compare-hostexplorer)
- [Full Switching Guide](https://wndsoftware.com/switch) | [Migration Readiness Report](https://wndsoftware.com/migration-readiness-report)

## Enterprise Security & Deployment

- **Post-Quantum TLS 1.3** and strict certificate trust controls.
- **Zero-repackage deployment:** Microsoft Intune, Group Policy (ADMX), Jamf, Kandji, Mosyle, and Linux `/etc/wnd-terminal/policy.json`.
- **EHLLAPI and COM compatibility:** Drop-in DLL and COM support for existing PCOMM, Extra!, and Reflection automation scripts.
- **Documentation:** [Windows Install Guide](https://wndsoftware.com/docs/install-windows) | [Mac Install Guide](https://wndsoftware.com/docs/install-mac) | [Linux Install Guide](https://wndsoftware.com/docs/install-linux) | [All Docs](https://wndsoftware.com/docs/)
