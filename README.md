# NahiDeck Releases

This repository hosts official production builds, desktop client installers, and release checksums for **NahiDeck**.

## About NahiDeck

NahiDeck turns your Android device into a customizable control deck, system monitor, and media controller for your Windows or Linux PC. It works over local Wi-Fi, low-latency USB (with official ADB tools bundled directly inside the desktop app), and Bluetooth Low Energy (BLE) without requiring a cloud relay for daily operation.

- **System Monitoring:** Real-time CPU, GPU, RAM, and disk telemetry.
- **Media & Browser Control:** Control Spotify, YouTube, Apple Music, and active browser tabs via the companion extension.
- **Audio Mixer:** Adjust per-application volume and mute states independently.
- **Macros & Actions:** Trigger hotkeys, launch applications, run scripts, and manage OBS Studio scenes.
- **Smart Switch:** Automatically switch layouts based on your active desktop window.

---

## Downloads

The newest desktop builds are always available at fixed addresses, no matter which version is current:

- **[Download NahiDeck for Windows (.exe)](https://github.com/NahiDeck/nahideck-releases/releases/latest/download/NahiDeck-setup.exe)** (also available on the [Microsoft Store](https://apps.microsoft.com/store/detail/9P1JVB6MV0V0?cid=DevShareMWAPCS))
- **[Download NahiDeck for Linux (.deb)](https://github.com/NahiDeck/nahideck-releases/releases/latest/download/NahiDeck-linux-amd64.deb)** — Ubuntu, Debian, Linux Mint, Pop!_OS
- **[Download NahiDeck for Linux (.rpm)](https://github.com/NahiDeck/nahideck-releases/releases/latest/download/NahiDeck-linux-x86_64.rpm)** — Fedora, RHEL, Nobara, openSUSE
- **[Download NahiDeck for Linux (.AppImage)](https://github.com/NahiDeck/nahideck-releases/releases/latest/download/NahiDeck-linux-x86_64.AppImage)** — Arch, EndeavourOS, portable

You can also browse all versions and files on the **[Releases](https://github.com/NahiDeck/nahideck-releases/releases)** page.

| Platform | File | Architecture | Notes |
|---|---|---|---|
| Windows 10 / 11 | `NahiDeck-setup.exe` | 64-bit (x64) | NSIS installer (bundled ADB included) |
| Linux (Debian / Ubuntu) | `NahiDeck-linux-amd64.deb` | 64-bit (amd64) | Configures `udev` and firewall rules automatically |
| Linux (Fedora / openSUSE) | `NahiDeck-linux-x86_64.rpm` | 64-bit (x86_64) | Configures `udev` and firewall rules automatically |
| Linux (Portable) | `NahiDeck-linux-x86_64.AppImage` | 64-bit (x86_64) | Single-file bundle (GLIBC 2.35+) |

Each release includes `.sha256` checksum files alongside every installer, plus `install-udev.sh`, `99-nahideck-uinput.rules`, and `70-nahideck-android.rules` for Linux AppImage users.

### Linux AppImage Setup (Optional)

The `.deb` and `.rpm` packages configure virtual keyboard (`uinput`) and Android USB (`udev`) permissions automatically. If you use the **AppImage** and need hotkey/macro input or USB permissions, run once:

```bash
curl -fsSL https://github.com/NahiDeck/nahideck-releases/releases/latest/download/install-udev.sh | sudo sh
```

### Integrity Verification

**Windows (PowerShell):**

```powershell
Get-FileHash -Algorithm SHA256 .\NahiDeck-setup.exe
```

Compare the resulting hash with `NahiDeck-setup.exe.sha256` from the same release. They must be identical.

**Linux (Terminal):**

```bash
sha256sum -c NahiDeck-linux-amd64.deb.sha256
# or NahiDeck-linux-x86_64.rpm.sha256 / NahiDeck-linux-x86_64.AppImage.sha256
```

---

## Companion Apps

- **Mobile App (Android):** Available on [Google Play Store](https://play.google.com/store/apps/details?id=app.nahideck.mobile)
- **Windows Store:** Available on [Microsoft Store](https://apps.microsoft.com/store/detail/9P1JVB6MV0V0?cid=DevShareMWAPCS)
- **Browser Extension:** Available on [Chrome Web Store](https://chromewebstore.google.com/detail/nahideck-connect/nmmbmnggepnogpdpbocjafmapkhlijhb) and [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/nahideck-connect/)
- **Official Website:** [nahideck.github.io](https://nahideck.github.io)

---

## Bug Reports & Support

If you encounter issues or have feature requests, please report them through the app's built-in **Settings > Support** menu or open an issue on the main issue tracker.
