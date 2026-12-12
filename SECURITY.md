# Security policy

**English** · [Русский](#политика-безопасности)

## Supported versions

We fix security issues in the latest release only. Please update to the newest version before reporting.

| Version | Supported |
| --- | --- |
| 0.3.5 (build 25 for Windows and Android, build 23 for macOS and Linux), latest | Yes |
| Older builds | No, please update |

## Reporting a vulnerability

**Please do not open a public issue for security problems.**

Write to us privately through support:

- Email: [support@true-connect.app](mailto:support@true-connect.app)
- Telegram: [our bot](https://t.me/truevpn_rusbot)
- Website: [true-connect.app](https://true-connect.app)

Start your message with the word **Security** and include:

1. The app version and platform (shown in **Settings → About**).
2. What the problem is and what an attacker could do with it.
3. Steps to reproduce it, if you have them.

**Never send us your key, passwords or other people's data.** We don't need them to investigate.

Please give us reasonable time to fix the issue before you tell anyone else about it.

## How we protect releases

- Every release includes `SHA256SUMS.txt`. See [Verify your download](README.md#verify-your-download).
- On Windows, macOS and Android, the app installs an update only after checking the digital signature of the update list (Ed25519) and the SHA-256 checksum of the downloaded file.

---

## Политика безопасности

Уязвимости мы исправляем только в последнем выпуске. Перед тем как писать, обновитесь до свежей версии.

**Не создавайте открытый issue о проблемах безопасности.** Напишите нам лично через поддержку: на почту [support@true-connect.app](mailto:support@true-connect.app), в [Telegram-бот](https://t.me/truevpn_rusbot) или через сайт [true-connect.app](https://true-connect.app). Начните сообщение со слова **«Безопасность»** и укажите:

1. Версию приложения и систему (видно в «Настройки» → «О приложении»).
2. В чём проблема и что с её помощью может сделать злоумышленник.
3. Как её повторить, если знаете.

**Не присылайте ключ, пароли и чужие данные.** Чтобы разобраться, они нам не нужны.

Пожалуйста, дайте нам время на исправление и только потом рассказывайте о проблеме другим.

Как мы защищаем выпуски: к каждому выпуску приложен `SHA256SUMS.txt`, а на Windows, macOS и Android приложение ставит обновление только после проверки цифровой подписи списка обновлений (Ed25519) и суммы SHA-256 скачанного файла.
