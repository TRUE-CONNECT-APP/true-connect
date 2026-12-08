<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="App-Symbol von TRUE CONNECT">
</p>

<h1 align="center">TRUE CONNECT</h1>

<p align="center">
  <b>Sichere Verbindung und verschlüsselter Internetverkehr – mit einem Tipp.</b><br>
  Für Windows, macOS, Android und Linux.
</p>

<p align="center">
  <a href="https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest"><img alt="Neueste Version" src="https://img.shields.io/badge/release-0.3.5%20(build%2021)-c6ff2e?style=flat-square"></a>
  <img alt="Windows 10 und 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square">
  <img alt="macOS 13 oder neuer" src="https://img.shields.io/badge/macOS-13%2B-555555?style=flat-square">
  <img alt="Android 7.0 oder neuer" src="https://img.shields.io/badge/Android-7.0%2B-3ddc84?style=flat-square">
  <img alt="Linux Beta" src="https://img.shields.io/badge/Linux-beta-f5a623?style=flat-square">
  <img alt="Proprietäre Lizenz" src="https://img.shields.io/badge/license-proprietary-8b5cf6?style=flat-square">
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.es.md">Español</a> ·
  <b>Deutsch</b> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

---

## Was ist TRUE CONNECT?

TRUE CONNECT ist die App des Dienstes [TRUE CONNECT](https://true-connect.app) für Computer und Smartphone. Sie leitet deinen Internetverkehr über eine verschlüsselte Verbindung zu unseren Servern. Du meldest dich einmal mit dem Schlüssel aus deinem Konto an, tippst auf **Connect**, und die App erledigt den Rest: Sie wählt einen schnellen Server, verbindet sich neu, sobald das Netz zurück ist, und hält sich selbst aktuell.

In diesem Repository veröffentlichen wir installationsfertige Builds, Installationsanleitungen und das Änderungsprotokoll. Der Quellcode ist nicht öffentlich.

> Die App gibt es auf Englisch und Russisch. Auf dieser Seite nennen wir die Schaltflächen deshalb mit ihren englischen Namen.

## Funktionen

- **Anmeldung per Schlüssel.** Kopiere den Schlüssel aus deinem [Konto](https://true-connect.app/cabinet) oder aus dem Telegram-Bot und füge ihn in die App ein. Kein Passwort, das du dir merken musst.
- **Automatisch der beste Server.** Die App wählt einen schnellen Server und wechselt zu einem anderen, wenn er nicht mehr antwortet. Du kannst das Land auch selbst wählen und Favoriten markieren.
- **Latenz auf einen Blick.** Jedes Land zeigt seine Antwortzeit in Millisekunden mit der Einstufung schnell, mittel oder langsam, gemessen vor dem Verbinden.
- **Smart Route.** Manche russischen Websites können direkt geöffnet werden, alles andere läuft über die sichere Verbindung. Eigene Ausnahmen lassen sich für Websites und unter Android auch für Apps anlegen.
- **Kill Switch.** Bricht die Verbindung ab, bleibt der Internetzugang gesperrt, bis sie wieder steht. Standardmäßig **aus**, einschalten lässt er sich in den Einstellungen (Windows, macOS, Android).
- **Beim Start verbinden, mit dem System starten.** Die App kann sich direkt beim Öffnen verbinden und unter Windows und macOS bei der Anmeldung starten. Beides ist standardmäßig aus.
- **Geräte-Limit im Blick.** Du siehst, wie viele Geräteplätze deines Abos belegt sind. Sind alle voll, führt ein Link direkt zu "My devices".
- **Signierte Updates.** Unter Windows, macOS und Android sucht die App beim Start und einmal täglich nach Updates und prüft jedes Update vor der Installation.
- **Klare Fehlercodes.** Jede Fehlermeldung zeigt einen kurzen Code wie `M-01` und die App-Version. So kann der Support schneller helfen.
- **Bericht für den Support.** Ein technisches Protokoll, das du als Datei speichern und uns schicken kannst. Dein Schlüssel ist nie enthalten.

## Screenshots

<table>
  <tr>
    <td align="center" width="32%"><img src="docs/images/screen-phone-main.png" alt="Startbildschirm unter Android" width="240"></td>
    <td align="center" width="32%"><img src="docs/images/screen-phone-servers.png" alt="Serverliste unter Android" width="240"></td>
  </tr>
  <tr>
    <td align="center">Startbildschirm</td>
    <td align="center">Server und Latenz</td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/screen-windows-main.png" alt="TRUE CONNECT unter Windows, getrennt" width="49%">
  <img src="docs/images/screen-windows-connected.png" alt="TRUE CONNECT unter Windows, verbunden" width="49%">
</p>

<p align="center"><sub>Die Screenshots zeigen die russische Oberfläche mit Beispieldaten.</sub></p>

## Download

Aktuelle Version: **0.3.5, Build 21** für Windows. Android, macOS und Linux bleiben bei **Build 19**: Dort hat sich nichts geändert. Die Links zeigen immer auf die neueste Version.

| System | Download | Voraussetzungen |
| --- | --- | --- |
| **Windows** | [TRUE-CONNECT-windows-x64-setup.exe](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-windows-x64-setup.exe) | Windows 10 oder 11, 64 Bit (x64) |
| **Android** | [TRUE-CONNECT-android.apk](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-android.apk) | Android 7.0 oder neuer |
| **macOS** | [TRUE-CONNECT-macos.dmg](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-macos.dmg) | macOS 13 Ventura oder neuer, Intel oder Apple Silicon (eine Datei für beide) |
| **Linux x64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.AppImage) | glibc 2.35 oder neuer, systemd, polkit, nftables |
| **Linux arm64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.AppImage) | glibc 2.35 oder neuer, systemd, polkit, nftables |

Schritt-für-Schritt-Anleitungen (auf Englisch): [Windows](docs/install-windows.md) · [Android](docs/install-android.md) · [macOS](docs/install-macos.md) · [Linux](docs/install-linux.md)

> [!NOTE]
> **Linux ist eine frühe Beta.** Die Pakete lassen sich installieren, die Verbindung wird aber noch auf echten Systemen getestet und funktioniert womöglich nicht auf jeder Distribution. Die Linux-Beta hat keinen Kill Switch, und automatische Updates sind für Linux noch nicht aktiviert.

## Schnellstart

1. **App installieren.** Lade die Datei für dein System aus der Tabelle herunter und folge der passenden Anleitung.
2. **Schlüssel kopieren.** Melde dich in deinem [Konto](https://true-connect.app/cabinet) an, öffne den Bereich «Доступы» (Zugänge) und tippe neben deinem Abo-Link auf «Скопировать» (Kopieren). Den Schlüssel bekommst du auch über den [Telegram-Bot](https://t.me/truevpn_rusbot).
3. **Verbinden.** Öffne TRUE CONNECT, tippe auf **Paste**, dann auf **Sign in** und dann auf die große Schaltfläche **Connect**. Beim ersten Mal fragt das System nach einer Erlaubnis. Erlaube es.

## Warum zeigt mein System eine Warnung?

Die App kommt direkt von uns und nicht aus einem App Store, und sie hat noch keine kostenpflichtige Herausgeber-Signatur. Deshalb ist das System beim ersten Mal vorsichtig:

- **Windows** zeigt das blaue Fenster „Der Computer wurde durch Windows geschützt“. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**. Außerdem fragt Windows, ob die App Änderungen an deinem Gerät vornehmen darf – bei der Installation und bei jedem Start. Klicke auf **Ja**.
- **Android** bittet dich, Installationen aus dieser Quelle zuzulassen, und zeigt eventuell eine Prüfung durch Google Play Protect. Lass die Installation zu und wähle **Trotzdem installieren**.
- **macOS** meldet, dass der Entwickler nicht überprüft werden kann. Unter macOS 13 und 14: Rechtsklick auf die App und **Öffnen** wählen. Ab macOS 15: **Systemeinstellungen → Datenschutz & Sicherheit** öffnen und auf **Dennoch öffnen** klicken.

Das ist nur einmal nötig. Die Anleitungen zeigen jeden Schritt.

## Download prüfen

Jede Version enthält eine Datei `SHA256SUMS.txt` mit der SHA-256-Prüfsumme jeder Datei. Vergleiche sie mit der Prüfsumme deiner heruntergeladenen Datei:

```powershell
# Windows (PowerShell)
Get-FileHash .\TRUE-CONNECT-windows-x64-setup.exe -Algorithm SHA256
```

```sh
# macOS
shasum -a 256 TRUE-CONNECT-macos.dmg

# Linux: prüft alle heruntergeladenen Dateien aus SHA256SUMS.txt
sha256sum --check --ignore-missing SHA256SUMS.txt
```

Stimmen die Prüfsummen nicht überein, installiere die Datei nicht. Lade sie erneut herunter oder [schreib uns](#support).

## Updates

Unter Windows, macOS und Android sucht die App beim Start und einmal täglich nach einer neuen Version. Sofort prüfen: **Settings → About → Check for updates → Update**.

Vor der Installation prüft die App die digitale Signatur der Update-Liste (Ed25519) und die SHA-256-Prüfsumme der heruntergeladenen Datei.

- **Windows:** Das Update installiert sich selbst. Das Fenster schließt sich und öffnet sich nach etwa einer Minute wieder.
- **Android:** Der Installer des Systems öffnet sich. Erlaube TRUE CONNECT beim ersten Mal, Apps zu installieren.
- **macOS:** Die App öffnet das neue Disk-Image. Beende TRUE CONNECT (Cmd+Q), zieh das Symbol in „Programme“ und wähle **Ersetzen**.
- **Linux-Beta:** Lade das neue Paket unter [Releases](https://github.com/TRUE-CONNECT-APP/true-connect/releases) herunter und installiere es über das alte.

## Datenschutz und Sicherheit

- **Dein Schlüssel wird verschlüsselt gespeichert:** unter Android im Android Keystore, unter Windows mit DPAPI und unter macOS in einer verschlüsselten Datei, die an deinen Mac und dein Benutzerkonto gebunden ist.
- **Was die App an unsere Website sendet**, um dein Abo und die Zahl deiner Geräte zu prüfen: die App-Version, den Namen des Betriebssystems und eine Gerätekennung.
- **Der Support-Bericht enthält nie deinen Schlüssel.** Ob du ihn schickst, entscheidest du.
- **Der Hintergrunddienst unter macOS** protokolliert nur Ereigniscodes, keine Adressen.
- Unsere [Datenschutzerklärung](https://true-connect.app/dokumenty/privacy) (auf Russisch) erklärt, was wir speichern und was nicht. Dort steht auch, dass wir den Inhalt des Datenverkehrs, der über den Dienst läuft, nicht überwachen.

Sicherheitslücke gefunden? Siehe [SECURITY.md](SECURITY.md).

## Support

- Website: [true-connect.app](https://true-connect.app)
- Dein Konto (Abo, Geräte, Schlüssel): [true-connect.app/cabinet](https://true-connect.app/cabinet)
- Telegram: [unser Bot](https://t.me/truevpn_rusbot)

Wenn du uns schreibst, gib bitte an:

1. Dein System und die App-Version (steht unter jeder Fehlermeldung und unter **Settings → About**).
2. Den Code unter der Fehlermeldung, zum Beispiel `M-01`, oder einen Screenshot.
3. Auf Nachfrage: die Datei aus **Settings → Show more → Report for support**.

Gib deinen Schlüssel nie an Fremde weiter und zeig ihn nicht auf Screenshots: Wer ihn hat, kann dein Abo nutzen.

## Änderungen

Siehe [CHANGELOG.md](CHANGELOG.md).

## Lizenz

Copyright © 2026 TRUE CONNECT. Alle Rechte vorbehalten. Proprietäre Software, siehe [LICENSE](LICENSE).

Die App enthält Komponenten von Drittanbietern unter deren eigenen Lizenzen, darunter Xray-core, libXray, Wintun sowie die Schriften Noto Color Emoji, Golos Text, Unbounded und Roboto.
