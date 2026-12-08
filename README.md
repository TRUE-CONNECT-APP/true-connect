<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="TRUE CONNECT app icon">
</p>

<h1 align="center">TRUE CONNECT</h1>

<p align="center">
  <b>A secure connection with internet traffic encryption, in one tap.</b><br>
  For Windows, macOS, Android and Linux.
</p>

<p align="center">
  <a href="https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest"><img alt="Latest release" src="https://img.shields.io/badge/release-0.3.5%20(build%2021)-c6ff2e?style=flat-square"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square">
  <img alt="macOS 13 or later" src="https://img.shields.io/badge/macOS-13%2B-555555?style=flat-square">
  <img alt="Android 7.0 or later" src="https://img.shields.io/badge/Android-7.0%2B-3ddc84?style=flat-square">
  <img alt="Linux beta" src="https://img.shields.io/badge/Linux-beta-f5a623?style=flat-square">
  <img alt="License: proprietary" src="https://img.shields.io/badge/license-proprietary-8b5cf6?style=flat-square">
</p>

<p align="center">
  <b>English</b> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

---

## What is TRUE CONNECT

TRUE CONNECT is the desktop and mobile app for the [TRUE CONNECT](https://true-connect.app) service. It sends your internet traffic through an encrypted connection to our servers. You sign in once with the key from your account, press **Connect**, and the app takes care of the rest: it picks a fast server, reconnects when the network comes back and keeps itself up to date.

This repository is where we publish ready-to-install builds, installation guides and the changelog. The source code is not public.

## Features

- **Sign in with a key.** Copy the key from your [account](https://true-connect.app/cabinet) or from the Telegram bot and paste it into the app. No passwords to remember.
- **Best server, automatically.** The app picks a fast server and switches to another one if it stops responding. You can also choose a country yourself and pin favourites.
- **Latency at a glance.** Every country shows its response time in milliseconds, marked as fast, fair or slow, measured before you connect. If another app on the device is answering the connection tests, the app says so instead of showing false numbers.
- **Smart route.** Some Russian sites can open directly while everything else goes through the secure connection. You can add your own exceptions for sites, and for apps on Android.
- **Kill switch.** If the connection drops, internet access stays closed until it is back. It is **off by default** and can be turned on in Settings (Windows, macOS, Android).
- **Connect on launch, start with the system.** The app can connect as soon as it opens, and on Windows and macOS it can start when you sign in. Both are off by default.
- **Device limit made clear.** The app shows how many of your subscription's device spots are in use and links straight to "My devices" when they are all taken.
- **Signed automatic updates.** Windows, macOS and Android builds check for updates at launch and once a day. Each update is verified before it is installed.
- **Clear error codes.** Every error screen shows a short code such as `M-01` plus the app version, so support can help faster.
- **Report for support.** A technical log you can save to a file and send us. Your key is never included.
- **Two interface languages.** English and Russian. The app follows your system language, and you can switch it in Settings.

## Screenshots

<table>
  <tr>
    <td align="center" width="32%"><img src="docs/images/screen-phone-main.png" alt="Main screen on Android" width="240"></td>
    <td align="center" width="32%"><img src="docs/images/screen-phone-servers.png" alt="Server list on Android" width="240"></td>
  </tr>
  <tr>
    <td align="center">Main screen</td>
    <td align="center">Server list with latency</td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/screen-windows-main.png" alt="TRUE CONNECT on Windows, disconnected" width="49%">
  <img src="docs/images/screen-windows-connected.png" alt="TRUE CONNECT on Windows, connected" width="49%">
</p>

<p align="center"><sub>Screenshots show the Russian interface with sample data.</sub></p>

## Download

Current version: **0.3.5, build 21** for Windows. Android, macOS and Linux stay on **build 19**: nothing changed for them. Every file below always points to the newest release.

| Platform | Download | Requirements |
| --- | --- | --- |
| **Windows** | [TRUE-CONNECT-windows-x64-setup.exe](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-windows-x64-setup.exe) | Windows 10 or 11, 64-bit (x64) |
| **Android** | [TRUE-CONNECT-android.apk](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-android.apk) | Android 7.0 or later |
| **macOS** | [TRUE-CONNECT-macos.dmg](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-macos.dmg) | macOS 13 Ventura or later, Intel or Apple silicon (one file for both) |
| **Linux x64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.AppImage) | glibc 2.35 or later, systemd, polkit, nftables |
| **Linux arm64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.AppImage) | glibc 2.35 or later, systemd, polkit, nftables |

Step-by-step guides: [Windows](docs/install-windows.md) · [Android](docs/install-android.md) · [macOS](docs/install-macos.md) · [Linux](docs/install-linux.md)

> [!NOTE]
> **Linux is a beta.** The packages are installed and removed in clean test environments on Ubuntu, Debian, Fedora, openSUSE and Arch, but real systems vary, so please tell us if something does not work. The Linux beta has no kill switch, and automatic updates for Linux are not switched on yet.

## Quick start

1. **Install the app.** Download the file for your system from the table above and follow its step-by-step guide: [Windows](docs/install-windows.md) · [Android](docs/install-android.md) · [macOS](docs/install-macos.md) · [Linux](docs/install-linux.md).
2. **Copy your key.** Sign in to your [account](https://true-connect.app/cabinet), open the «Доступы» (Access) section and press «Скопировать» (Copy) next to your subscription link. You can also get the key from the [Telegram bot](https://t.me/truevpn_rusbot).
3. **Connect.** Open TRUE CONNECT, press **Paste**, then **Sign in**, then the big **Connect** button. The first time, your system will ask for permission: allow it.

## Why does my system show a warning?

The app is downloaded from us, not from an app store, and it does not have a paid publisher signature yet. That is why the system is cautious the first time:

- **Windows** shows a blue "Windows protected your PC" window. Click **More info**, then **Run anyway**. Windows also asks "Do you want to allow this app to make changes to your device?" during installation and every time you start the app. Click **Yes**.
- **Android** asks you to allow installs from this source and may show a Google Play Protect check. Allow the install and choose **Install anyway**.
- **macOS** says it cannot check the developer. On macOS 13 and 14, right-click the app and choose **Open**. On macOS 15 and later, go to **System Settings → Privacy & Security** and click **Open Anyway**.

Each guide shows exactly what to press. You only need to do this once.

## Verify your download

Every release includes a `SHA256SUMS.txt` file with the SHA-256 checksum of each file. Compare it with the checksum of the file you downloaded:

```powershell
# Windows (PowerShell)
Get-FileHash .\TRUE-CONNECT-windows-x64-setup.exe -Algorithm SHA256
```

```sh
# macOS
shasum -a 256 TRUE-CONNECT-macos.dmg

# Linux: checks every downloaded file listed in SHA256SUMS.txt
sha256sum --check --ignore-missing SHA256SUMS.txt
```

If the checksums do not match, do not install the file. Download it again or [contact support](#support).

## Updates

On Windows, macOS and Android the app checks for a new version at launch and once a day. To check right now, open **Settings → About → Check for updates → Update**.

Before an update is installed, the app verifies the digital signature of the update list (Ed25519) and the SHA-256 checksum of the downloaded file.

- **Windows:** the update installs on its own. The window closes and reopens in about a minute.
- **Android:** the system installer opens. The first time, allow TRUE CONNECT to install apps.
- **macOS:** the app opens the new disk image. Quit TRUE CONNECT (Cmd+Q), drag the icon onto Applications and choose **Replace**.
- **Linux beta:** download the new package from [Releases](https://github.com/TRUE-CONNECT-APP/true-connect/releases) and install it over the old one.

## Privacy and security

- **Your key is stored encrypted:** in Android Keystore on Android, with Windows DPAPI on Windows, and in an encrypted file tied to your Mac and user account on macOS.
- **What the app sends to our website** to check your subscription and the number of devices: the app version, the name of the operating system and a device identifier.
- **The support report never contains your key.** You decide whether to send it.
- **The macOS background service** logs event codes only, without addresses.
- Our [privacy policy](https://true-connect.app/dokumenty/privacy) explains what we keep and what we don't. It states that we do not monitor the content of the traffic that passes through the service.

Found a security issue? Please see [SECURITY.md](SECURITY.md).

## Support

- Website: [true-connect.app](https://true-connect.app)
- Your account (subscription, devices, key): [true-connect.app/cabinet](https://true-connect.app/cabinet)
- Telegram: [our bot](https://t.me/truevpn_rusbot)

When you write to us, please include:

1. Your system and the app version (shown under any error and in **Settings → About**).
2. The code under the error, for example `M-01`, or a screenshot of the screen.
3. If we ask for it: the file from **Settings → Show more → Report for support**.

Never share your key with strangers or show it in screenshots: anyone with it can use your subscription.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Copyright © 2026 TRUE CONNECT. All rights reserved. This software is proprietary; see [LICENSE](LICENSE).

The app includes third-party components under their own licenses, among them Xray-core, libXray, Wintun and the Noto Color Emoji, Golos Text, Unbounded and Roboto fonts.
