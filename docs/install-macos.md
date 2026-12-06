# Install TRUE CONNECT on a Mac

**English** · [Русский](install-macos.ru.md)

This takes about five minutes. You will need:

- A Mac with **macOS 13 Ventura or later** (13, 14 Sonoma, 15 Sequoia, 26 Tahoe). Intel or Apple silicon (M1 and newer): the same file works on both. To check your version, open the Apple menu → **About This Mac**. On macOS 12 and older the app will not start.
- Your Mac's **administrator password**.
- Your **key**. It is in your [account](https://true-connect.app/cabinet), section «Доступы» (Access), next to your subscription link. You can also get it from our [Telegram bot](https://t.me/truevpn_rusbot).

## Step 1. Download

Download **[TRUE-CONNECT-macos.dmg](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-macos.dmg)** (about 58 MB). If Safari asks whether to allow downloads from this site, click **Allow**.

## Step 2. Move the app to Applications

1. Open the downloaded **TRUE-CONNECT-macos.dmg**. A window appears with the TRUE CONNECT icon and the Applications folder.
2. Drag the **TRUE CONNECT** icon onto **Applications**.
3. Open TRUE CONNECT from the **Applications** folder (not from the disk image window).

## Step 3. "Apple could not verify the developer"

The first time, your Mac stops the app and says it can't check the developer. This is expected: the app does not have an Apple signature yet. **Don't move it to the Trash.** Then:

**macOS 13 and 14**

1. In **Applications**, right-click **TRUE CONNECT** (or click while holding **Control**).
2. Choose **Open**, then click **Open** again.

Didn't work? Do it the macOS 15 way below.

**macOS 15 and 26**

1. Try to open the app normally once, then close the warning (click **Done**).
2. Open **System Settings → Privacy & Security** and scroll down.
3. Next to the line about TRUE CONNECT, click **Open Anyway**.
4. Enter your Mac password and confirm opening once more.

The **Open Anyway** button stays there for about an hour after you tried to open the app. If you can't find it, open the app again and the button comes back.

You only need to do this once.

<details>
<summary>No button at all? (advanced)</summary>

Open **Terminal** and run:

```sh
xattr -dr com.apple.quarantine "/Applications/TRUE CONNECT.app"
```

Then open the app as usual.
</details>

## Step 4. Sign in

The first time, the app shows a short "Before you start" screen. It says your Mac will ask for the administrator password once. Click **Got it, continue**.

1. Click **Paste**. Your key appears in the field.
2. Click **Sign in**.

## Step 5. Connect

Click the big **Connect** button.

The first time, your Mac asks for the **administrator password** (or Touch ID). The app needs it once to install its background service, which protects the whole computer and not just one browser. The window title may say **osascript**: that is a standard macOS tool the app uses to ask for the password.

You may also see a notification **"Background Items Added"**. You don't need to do anything. Just don't turn this item off in **System Settings → General → Login Items**, or the connection will stop working.

After a few seconds you will see **Connected**. To stop, click the same button: **Disconnect**.

## Good to know

- There is no menu bar icon yet. Closing the window quits the app, and the connection stops a few seconds later.
- **Kill switch** (Settings) keeps the internet closed if the connection drops. It is off by default.
- **Start at login** (Settings) opens the app when you sign in to your Mac.

## Updates

The app checks for updates when it starts and once a day. To check yourself: **Settings → About → Check for updates → Update**.

On a Mac the last step is manual:

1. A window with the new version opens.
2. Quit TRUE CONNECT (**Cmd+Q**). A running app can't be replaced.
3. Drag the TRUE CONNECT icon from that window onto **Applications** and choose **Replace**.
4. Open the app again. The first time you click **Connect**, your Mac may ask for the administrator password again to update the service.

## Uninstall

First remove the service, then the app. Open **Terminal** and run one line:

```sh
sudo /bin/sh "/Applications/TRUE CONNECT.app/Contents/Resources/service/uninstall.sh"
```

It stops the service, restores your network settings and removes its files. Add `--all` at the end to also delete your sign-in and settings. Then drag the app to the Trash.

If you only drag the app to the Trash, the service stays on your Mac.

## Need help?

| You see | What to do |
| --- | --- |
| **Allow the connection on this device to continue** | The password window was closed. Click **Connect** again and enter the password. |
| **Could not start the connection** | Click **Connect** again. If it repeats, send us the report (see below). |
| No internet after a failure | Run `sudo "/Library/PrivilegedHelperTools/app.trueconnect.helper" --restore` in Terminal. It restores your network settings. |
| **All spots are taken** | Your subscription has a device limit. Click **My devices** and unlink an old device, or **Add devices**. |
| Any other error | Note the code under the message (for example `M-01`) and write to us. |

Write to us in [Telegram](https://t.me/truevpn_rusbot) or through [true-connect.app](https://true-connect.app). If we ask for it, send the file from **Settings → Show more → Report for support** (it is saved to **Documents**). Your key is not in that file.
