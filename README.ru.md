<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="Значок приложения TRUE CONNECT">
</p>

<h1 align="center">TRUE CONNECT</h1>

<p align="center">
  <b>Защищённое подключение и шифрование интернет-трафика одной кнопкой.</b><br>
  Для Windows, macOS, Android и Linux.
</p>

<p align="center">
  <a href="https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest"><img alt="Последний выпуск" src="https://img.shields.io/badge/release-0.3.5%20(build%2021)-c6ff2e?style=flat-square"></a>
  <img alt="Windows 10 и 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square">
  <img alt="macOS 13 и новее" src="https://img.shields.io/badge/macOS-13%2B-555555?style=flat-square">
  <img alt="Android 7.0 и новее" src="https://img.shields.io/badge/Android-7.0%2B-3ddc84?style=flat-square">
  <img alt="Linux, бета" src="https://img.shields.io/badge/Linux-beta-f5a623?style=flat-square">
  <img alt="Лицензия: собственная" src="https://img.shields.io/badge/license-proprietary-8b5cf6?style=flat-square">
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Русский</b> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

---

## Что это

TRUE CONNECT: приложение сервиса [TRUE CONNECT](https://true-connect.app) для компьютера и телефона. Оно пропускает интернет через зашифрованное соединение с нашими серверами. Вы один раз входите по ключу из личного кабинета и нажимаете **«Подключить»**. Дальше приложение справляется само: подберёт быстрый сервер, переподключится, когда вернётся сеть, и вовремя обновится.

Здесь лежат готовые сборки, инструкции по установке и список изменений. Исходный код закрыт.

## Что умеет

- **Вход по ключу.** Скопируйте ключ в [личном кабинете](https://true-connect.app/cabinet) или в Telegram-боте и вставьте в приложение. Запоминать пароль не нужно.
- **Лучший сервер сам.** Приложение выбирает быстрый сервер, а если тот перестал отвечать, переходит на другой. Страну можно выбрать и вручную, любимые отметить короной.
- **Отклик виден сразу.** У каждой страны стоит время отклика в миллисекундах и пометка: быстро, средне или медленно. Замер идёт до подключения.
- **Умный маршрут.** Часть российских сайтов открывается напрямую, остальное идёт через защиту. Свои исключения можно добавить для сайтов, а на Android ещё и для приложений.
- **KillSwitch, защита при обрыве.** Если связь пропала, интернет остаётся закрытым, пока она не вернётся. **По умолчанию выключена**, включается в настройках (Windows, macOS, Android).
- **Подключение при запуске и автозапуск.** Приложение может подключаться сразу при открытии, а на Windows и macOS ещё и запускаться при входе в систему. Обе настройки по умолчанию выключены.
- **Понятный лимит устройств.** Видно, сколько мест подписки занято. Если все заняты, кнопка «Мои устройства» сразу ведёт в кабинет.
- **Обновления с подписью.** Сборки для Windows, macOS и Android проверяют новую версию при запуске и раз в сутки. Перед установкой обновление проверяется.
- **Коды ошибок.** Под каждой ошибкой короткий код, например `М-01`, и версия приложения. С ними поддержка разбирается быстрее.
- **Отчёт для поддержки.** Технический журнал в файл, который можно прислать нам. Ключа в нём нет.
- **Два языка.** Русский и английский. Приложение берёт язык системы, поменять его можно в настройках.

## Как выглядит

<table>
  <tr>
    <td align="center" width="32%"><img src="docs/images/screen-phone-main.png" alt="Главный экран на Android" width="240"></td>
    <td align="center" width="32%"><img src="docs/images/screen-phone-servers.png" alt="Список серверов на Android" width="240"></td>
  </tr>
  <tr>
    <td align="center">Главный экран</td>
    <td align="center">Серверы и отклик</td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/screen-windows-main.png" alt="TRUE CONNECT на Windows, отключено" width="49%">
  <img src="docs/images/screen-windows-connected.png" alt="TRUE CONNECT на Windows, подключено" width="49%">
</p>

<p align="center"><sub>На снимках пример с ненастоящими данными.</sub></p>

## Скачать

Сейчас актуальна версия **0.3.5, сборка 21** для Windows. Для Android, macOS и Linux остаётся **сборка 19**: там ничего не менялось. Ссылки ниже всегда ведут на самый свежий выпуск.

| Система | Файл | Что нужно |
| --- | --- | --- |
| **Windows** | [TRUE-CONNECT-windows-x64-setup.exe](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-windows-x64-setup.exe) | Windows 10 или 11, 64 бита (x64) |
| **Android** | [TRUE-CONNECT-android.apk](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-android.apk) | Android 7.0 и новее |
| **macOS** | [TRUE-CONNECT-macos.dmg](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-macos.dmg) | macOS 13 Ventura и новее, Intel или чип Apple (файл один на оба) |
| **Linux x64** `бета` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.AppImage) | glibc 2.35 и новее, systemd, polkit, nftables |
| **Linux arm64** `бета` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.AppImage) | glibc 2.35 и новее, systemd, polkit, nftables |

Инструкции по шагам: [Windows](docs/install-windows.ru.md) · [Android](docs/install-android.ru.md) · [macOS](docs/install-macos.ru.md) · [Linux](docs/install-linux.ru.md)

> [!NOTE]
> **Linux пока в ранней бете.** Пакеты ставятся, а подключение ещё проверяем на настоящих системах, и на каких-то дистрибутивах оно может не заработать. В бете для Linux нет KillSwitch, и автообновления для Linux ещё не включены.

## Быстрый старт

1. **Поставьте приложение.** Скачайте файл для своей системы из таблицы выше. Что нажимать, написано в инструкции: [Windows](docs/install-windows.ru.md) · [Android](docs/install-android.ru.md) · [macOS](docs/install-macos.ru.md) · [Linux](docs/install-linux.ru.md).
2. **Скопируйте ключ.** Зайдите в [личный кабинет](https://true-connect.app/cabinet), откройте раздел «Доступы» и нажмите «Скопировать» рядом со ссылкой-подпиской. Ключ есть и в [Telegram-боте](https://t.me/truevpn_rusbot).
3. **Подключитесь.** Откройте TRUE CONNECT, нажмите **«Вставить»**, потом **«Войти»**, потом большую кнопку **«Подключить»**. В первый раз система спросит разрешение. Разрешите.

## Почему система предупреждает

Приложение скачивается с нашего сайта, а не из магазина, и платной подписи издателя у него пока нет. Поэтому в первый раз система осторожничает:

- **Windows** покажет синее окно «Windows защитила ваш компьютер». Нажмите **«Подробнее»**, затем **«Выполнить в любом случае»**. Ещё Windows спросит «Разрешить этому приложению вносить изменения на вашем устройстве?». Так будет при установке и при каждом запуске. Нажимайте **«Да»**.
- **Android** попросит разрешить установку из этого источника и может показать проверку Play Protect. Разрешите и нажмите **«Всё равно установить»**.
- **macOS** напишет, что не может проверить разработчика. На macOS 13 и 14 щёлкните по приложению правой кнопкой и выберите **«Открыть»**. На macOS 15 и новее откройте **«Системные настройки» → «Конфиденциальность и безопасность»** и нажмите **«Всё равно открыть»**.

В инструкциях всё расписано по шагам. Делать это нужно один раз.

## Как проверить файл

К каждому выпуску приложен файл `SHA256SUMS.txt` с контрольными суммами SHA-256. Сравните сумму из него с суммой скачанного файла:

```powershell
# Windows (PowerShell)
Get-FileHash .\TRUE-CONNECT-windows-x64-setup.exe -Algorithm SHA256
```

```sh
# macOS
shasum -a 256 TRUE-CONNECT-macos.dmg

# Linux: проверит все скачанные файлы из SHA256SUMS.txt
sha256sum --check --ignore-missing SHA256SUMS.txt
```

Если суммы не совпали, не ставьте файл. Скачайте заново или [напишите нам](#поддержка).

## Обновления

На Windows, macOS и Android приложение ищет новую версию при запуске и раз в сутки. Проверить вручную: **«Настройки» → «О приложении» → «Проверить обновления» → «Обновить»**.

Перед установкой приложение сверяет цифровую подпись списка обновлений (Ed25519) и контрольную сумму SHA-256 скачанного файла.

- **Windows:** обновление ставится само. Окно закроется и примерно через минуту откроется снова.
- **Android:** откроется окно установки. В первый раз разрешите TRUE CONNECT устанавливать приложения.
- **macOS:** откроется окно с новой версией. Закройте TRUE CONNECT (Cmd+Q), перетащите значок на «Программы» и выберите «Заменить».
- **Linux, бета:** скачайте новый пакет на странице [Releases](https://github.com/TRUE-CONNECT-APP/true-connect/releases) и поставьте поверх старого.

## Приватность и безопасность

- **Ключ хранится зашифрованным.** На Android в Android Keystore, на Windows через DPAPI, на Mac в зашифрованном файле, привязанном к компьютеру и пользователю.
- **Что приложение отправляет на наш сайт**, чтобы проверить подписку и число устройств: версию приложения, название системы и идентификатор устройства.
- **В отчёте для поддержки ключа нет.** Отправлять его или нет, решаете вы.
- **Служба на Mac** пишет в журнал только коды событий, без адресов.
- Что мы храним и чего не храним, написано в [политике конфиденциальности](https://true-connect.app/dokumenty/privacy). Там же сказано, что содержание трафика, который идёт через сервис, мы не отслеживаем.

Нашли уязвимость? Загляните в [SECURITY.md](SECURITY.md).

## Поддержка

- Сайт: [true-connect.app](https://true-connect.app)
- Личный кабинет (подписка, устройства, ключ): [true-connect.app/cabinet](https://true-connect.app/cabinet)
- Telegram: [наш бот](https://t.me/truevpn_rusbot)

Чтобы мы быстрее помогли, пришлите:

1. Систему и версию приложения (она видна под любой ошибкой и в «Настройки» → «О приложении»).
2. Код под ошибкой, например `М-01`, или снимок экрана.
3. Если попросим, файл из «Настройки» → «Показать ещё» → «Отчёт для поддержки».

Не отправляйте ключ посторонним и не показывайте его на снимках экрана: по нему подключаются к вашей подписке.

## Что нового

Смотрите [CHANGELOG.md](CHANGELOG.md).

## Лицензия

© 2026 TRUE CONNECT. Все права защищены. Программа не открытая, подробности в [LICENSE](LICENSE).

В приложении есть сторонние компоненты со своими лицензиями, среди них Xray-core, libXray, Wintun и шрифты Noto Color Emoji, Golos Text, Unbounded и Roboto.
