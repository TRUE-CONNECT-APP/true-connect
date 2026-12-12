# Changelog

All notable changes to the TRUE CONNECT app. Newest first.
Version numbers follow the pattern `0.3.5 (build 18)`: the build number grows with every release.

## 0.3.5 (build 25) — 2026-12-12

New builds for Windows and Android. macOS and Linux stay on build 23 and there is no new file for them. Build 24 was not published here; its changes are included in this build.

### Added
- **Built-in traffic protection.** TRUE CONNECT blocks torrent traffic, connections to mining pools and connections to known addresses linked to infected devices.
- **Clear warnings.** When TRUE CONNECT can identify the app, the warning shows its name and tells you what to do.

### Fixed
- **Windows: no more getting stuck after a dropped connection.** TRUE CONNECT reconnects without restarting your computer.

### Unchanged
- Browsing, games and calls work as before. Devices on your home network and sites that open directly are not affected.

## 0.3.5 (build 23) — 2026-12-10

New builds for Windows, Android, macOS and Linux.

### Changed
- **Mobile internet now expands.** Tap the arrow and pick a server yourself, or keep **AUTO**.
- **Mobile internet servers show their ping.** The crown adds a server to **Favorites**.

## 0.3.5 (build 22) — 2026-12-10

New builds for Windows, Android, macOS and Linux.

### Added
- **Add your subscription from the website with one button.** TRUE CONNECT opens by itself and asks whether to add the key. A key you have not approved is never added. If the new key does not work (the subscription has ended, all places are taken or it is paused), your previous key stays in place.
- **An app number like `TC-XXXX-XXXX`.** Mention it when you write to support.

### Changed
- **Windows, Android and macOS: updates are checked on every launch.** **Later** postpones only the version that was offered.

## 0.3.5 (build 21) — 2026-12-08

Windows only. Android, macOS and Linux stay on build 19 and there is no new file for them. Build 20 was never released; its changes are included here.

### Fixed
- **Windows: Disconnect no longer closes the app.** On some computers the app quit on the first or second **Disconnect**.
- **Windows:** connecting again right after **Disconnect** no longer starts in "No network" when Windows has not yet re-checked the network, for example while another tunnel app is running.
- **Windows:** while the previous connection is closing, the screen says "Closing the previous connection…" instead of "Connecting…".
- **Windows:** the "previous connection is still closing" error is less likely. The app now waits up to 30 seconds (it was 15) for the old network adapter to be removed and retries the removal once.
- **Windows:** starting the app a second time while the first copy is still closing no longer does nothing. The new copy waits a few seconds and opens.

### Changed
- **Windows: the close button (X) hides the window to the notification area.** The connection keeps running. To quit, right-click the TRUE CONNECT icon in the tray and choose **Quit**. Updates and uninstalling still close the app on their own.
- **Windows: a small diagnostic log** is kept in the installation folder (two files of up to 256 KB, readable only by administrators). It records short event names and error codes, with keys, addresses and file paths filtered out, and is removed when you uninstall. If the previous run ended unexpectedly, the next one notes it, so support can see what happened from the report in the app.

## 0.3.5 (build 19) — 2026-12-07

### Added
- **Live grid background** behind every screen. It pauses in the background and stays still with **Reduce motion** on.
- **Spring press** on server and settings rows; the selection check mark and the AUTO badge appear with the same motion.

### Fixed
- **Latency with another tunnel app running.** When another app on the device answers connection tests on your own computer, every country used to show about 1 ms and the best server was picked at random. The app now detects this, shows a note instead of false numbers and keeps the subscription order.
- **Linux:** first start with no `sg`, no `newgrp` and no re-login. The launcher no longer depends on `sg`, which some distributions (for example Ubuntu 26.04) do not ship.
- **Linux:** the service socket stays closed to other local users and group membership is checked on every connection; a reload can no longer switch the service off.
- **Linux:** the AppImage starts on a system without GTK 3 installed.
- **Linux:** the .deb, .rpm and Arch packages install when `/opt` is writable by everyone.

### Changed
- The TRUE CONNECT wordmark has a lime CONNECT.
- Better spacing in Settings; **Sign out / use another key** is a red button.

## 0.3.5 (build 18) — 2026-12-05

### Added
- **macOS app.** One universal file for Intel and Apple silicon, macOS 13 or later. A background service handles the connection; your Mac asks for the administrator password once. Includes the kill switch (off by default) and in-app updates: the app opens the new disk image, asks you to quit it first and keeps the instructions on screen.
- **Linux beta** (published 2026-12-06): packages for x86_64 and arm64 in four formats: `.deb`, `.rpm`, Arch `.pkg.tar.zst` and `.AppImage`. Tray icon and "Start at login". No kill switch yet, and automatic updates for Linux are not switched on yet.

### Fixed
- **Settings → About → Check for updates** now finds and installs new builds on Windows and Android.

## 0.3.5 (build 17) — 2026-12-04

### Changed
- **Kill switch is off by default** on Windows and Android. After this update it is switched off once for everyone. If you turn it on again, it stays on after restarts and later updates.

## 0.3.5 (build 16) — 2026-12-04

### Added
- **Status codes.** Every error shows a short code (for example `M-01`) and the app version, so support can see what happened from a screenshot.

### Fixed
- **Windows:** connecting again right after **Disconnect** works again.

### Changed
- Updated icons throughout the app.

## 0.3.5 (build 15) — 2026-12-04

### Added
- **Latency** in milliseconds next to every country, next to **Best server** and on the main screen.
- **Kill switch:** if the connection drops, the internet stays closed until it is back or you press **Disconnect**.

### Changed
- New design: a larger subscription card with a **Renew** button and a clear **Best server / AUTO** card.
- Clearer errors: separate screens for **All spots are taken** and **Your subscription has ended**, each with buttons; a quiet re-check after "The server is not responding".
- Smoother animation of the connect button.
- The update screen no longer offers **Cancel** in the middle of installation.

### Fixed
- **Android 11 and later:** the connection could fail to start.

## 0.3.5 (builds 12–14) — 2026-12-03

### Added
- **Verified in-app updates.** The app checks the digital signature of the update list and the checksum of the downloaded file before installing it.
