# Install TRUE CONNECT on Linux (beta)

**English** · [Русский](install-linux.ru.md)

> [!IMPORTANT]
> **This is a beta.** The packages are installed, reinstalled and removed in clean test environments on Ubuntu 22.04 and 24.04, Debian 12, Fedora, openSUSE Tumbleweed and Arch (Manjaro on arm64), but real systems vary and the connection may not work on every distribution.
> - The Linux beta has **no kill switch**.
> - **Automatic updates are not switched on** for Linux yet. Install new versions by hand (see [Updates](#updates)).
>
> If something doesn't work, please [tell us](#need-help). It helps us finish Linux support sooner.

## What you need

- A 64-bit computer: **x86_64** (most PCs) or **arm64** (aarch64). Not sure? Run `uname -m` in a terminal.
- A distribution with **glibc 2.35 or later**, for example Ubuntu 22.04 or later, or Debian 12 or later.
- **systemd**, **polkit**, **nftables**, **iproute2** and **Python 3.8+**. The .deb, .rpm and Arch packages pull these in automatically.
- Your user's **administrator (sudo) password**.
- Your **key**. It is in your [account](https://true-connect.app/cabinet), section «Доступы» (Access), next to your subscription link. You can also get it from our [Telegram bot](https://t.me/truevpn_rusbot).

## Step 1. Choose your package

| Your system | x86_64 | arm64 |
| --- | --- | --- |
| Debian, Ubuntu, Linux Mint | [true-connect-linux-x64.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.deb) | [true-connect-linux-arm64.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.deb) |
| Fedora, openSUSE | [true-connect-linux-x64.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.rpm) | [true-connect-linux-arm64.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.rpm) |
| Arch, Manjaro | [true-connect-linux-x64.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.pkg.tar.zst) | [true-connect-linux-arm64.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.pkg.tar.zst) |
| Anything else | [true-connect-linux-x64.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.AppImage) | [true-connect-linux-arm64.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.AppImage) |

We recommend checking the file first: download `SHA256SUMS.txt` from the same release into the same folder and run `sha256sum --check --ignore-missing SHA256SUMS.txt`. Every line should end with `OK`. If one says `FAILED`, do not install that file.

## Step 2. Install

Open a terminal in the folder with the downloaded file (usually `~/Downloads`). The examples use x86_64; for arm64, replace `x64` with `arm64`.

**Debian, Ubuntu, Linux Mint**

```sh
sudo apt install ./true-connect-linux-x64.deb
```

**Fedora**

```sh
sudo dnf install ./true-connect-linux-x64.rpm
```

**openSUSE**

```sh
sudo zypper install ./true-connect-linux-x64.rpm
```

**Arch, Manjaro**

```sh
sudo pacman -U ./true-connect-linux-x64.pkg.tar.zst
```

**AppImage**

Put the file where you want to keep it (for example `~/Applications`), then:

```sh
chmod +x true-connect-linux-x64.AppImage
./true-connect-linux-x64.AppImage
```

The first time, the AppImage offers to install the TRUE CONNECT service, which sets up the network. Agree and enter the administrator password. The app itself runs as your normal user. The AppImage also starts on a minimal system without GTK 3: it carries its own copy.

## Step 3. Start the app

Open **TRUE CONNECT** from your applications menu. Start it as your normal user, not as root.

The first time, the system asks for the administrator password once. This adds your user to the `true-connect` group, which allows you to use the TRUE CONNECT service. The app works right away: you do not need to log out and back in. Other users on the computer cannot use the service.

## Step 4. Sign in and connect

1. Click **Paste**. Your key appears in the field.
2. Click **Sign in**.
3. Click the big **Connect** button. After a few seconds you will see **Connected**.

## Tray icon

The app shows an icon in the panel (StatusNotifier). It works in KDE, XFCE, Cinnamon and MATE. On GNOME you may need the AppIndicator extension. Without it you can still open the window from the applications menu.

**Start at login** can be turned on in Settings. For the AppImage, move the file to its final place first. If you move it later, turn this option off and on again.

## Updates

During the beta, automatic updates for Linux are not switched on. When a new version comes out, download the new package from [Releases](https://github.com/TRUE-CONNECT-APP/true-connect/releases) and install it over the old one with the same command as in Step 2. For the AppImage, replace the old file with the new one.

## Uninstall

| Package | Command |
| --- | --- |
| .deb | `sudo apt remove true-connect` |
| .rpm (Fedora) | `sudo dnf remove true-connect` |
| .rpm (openSUSE) | `sudo zypper remove true-connect` |
| Arch | `sudo pacman -R true-connect` |
| AppImage | `./true-connect-linux-x64.AppImage --remove-service`, then delete the file |

## Need help?

- **The service could not be installed (AppImage).** It needs systemd, polkit, iproute2 and nftables. On image-based systems such as Silverblue or SteamOS, the service is stored in `/opt` and its settings in `/etc`, so these folders must be writable.
- **Any error in the app.** Note the code under the message (for example `M-01`).

Write to us in [Telegram](https://t.me/truevpn_rusbot) or through [true-connect.app](https://true-connect.app). Please mention your distribution and version, your architecture (`uname -m`) and which package you used. If we ask for it, send the file from **Settings → Show more → Report for support**. Your key is not in that file.
