# Как поставить TRUE CONNECT на Linux (бета)

[English](install-linux.md) · **Русский**

> [!IMPORTANT]
> **Это ранняя бета.** Пакеты ставятся, но подключение мы ещё проверяем на настоящих системах, и на каких-то дистрибутивах оно может не заработать.
> - На **Ubuntu 26.04** приложение пока не запускается.
> - В бете для Linux **нет KillSwitch**.
> - **Автообновления для Linux пока не включены.** Новые версии ставятся вручную (см. [Обновления](#обновления)).
>
> Если что-то не работает, [напишите нам](#если-что-то-не-так). Так мы быстрее доведём Linux до ума.

## Что понадобится

- Компьютер на 64 бита: **x86_64** (почти все ПК) или **arm64** (aarch64). Не знаете какой? Выполните в терминале `uname -m`.
- Дистрибутив с **glibc 2.35 или новее**, например Ubuntu 22.04 и новее или Debian 12 и новее.
- **systemd**, **polkit**, **nftables**, **iproute2** и **Python 3.8+**. Пакеты .deb, .rpm и для Arch подтянут их сами.
- **Пароль администратора** (sudo) вашего пользователя.
- Ваш **ключ**. Он лежит в [личном кабинете](https://true-connect.app/cabinet), в разделе «Доступы», рядом со ссылкой-подпиской. Ещё его можно взять в нашем [Telegram-боте](https://t.me/truevpn_rusbot).

## Шаг 1. Выберите пакет

| Ваша система | x86_64 | arm64 |
| --- | --- | --- |
| Debian, Ubuntu, Linux Mint | [true-connect-linux-x64.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.deb) | [true-connect-linux-arm64.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.deb) |
| Fedora, openSUSE | [true-connect-linux-x64.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.rpm) | [true-connect-linux-arm64.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.rpm) |
| Arch, Manjaro | [true-connect-linux-x64.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.pkg.tar.zst) | [true-connect-linux-arm64.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.pkg.tar.zst) |
| Любая другая | [true-connect-linux-x64.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.AppImage) | [true-connect-linux-arm64.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.AppImage) |

Файл лучше сначала проверить. Скачайте `SHA256SUMS.txt` из того же выпуска в ту же папку и выполните `sha256sum --check --ignore-missing SHA256SUMS.txt`.

## Шаг 2. Установите

Откройте терминал в папке со скачанным файлом (обычно `~/Downloads` или `~/Загрузки`). В примерах x86_64. Для arm64 замените `x64` на `arm64`.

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

Положите файл туда, где он будет жить (например, в `~/Applications`), и выполните:

```sh
chmod +x true-connect-linux-x64.AppImage
./true-connect-linux-x64.AppImage
```

В первый раз AppImage предложит поставить службу TRUE CONNECT, она настраивает сеть. Согласитесь и введите пароль администратора. Само приложение работает под вашим обычным пользователем.

## Шаг 3. Запустите приложение

Откройте **TRUE CONNECT** из меню приложений. Запускайте под своим обычным пользователем, не под root.

В первый раз система может спросить пароль администратора. Так ваш пользователь получает доступ к службе TRUE CONNECT.

## Шаг 4. Войдите и подключитесь

1. Нажмите **«Вставить»**. Ключ появится в поле.
2. Нажмите **«Войти»**.
3. Нажмите большую кнопку **«Подключить»**. Через несколько секунд появится **«Подключено»**.

## Значок на панели

Приложение показывает значок на панели (StatusNotifier). Он работает в KDE, XFCE, Cinnamon и MATE. В GNOME может понадобиться расширение AppIndicator. Без него окно всё равно открывается из меню приложений.

**«Запускать при входе в систему»** включается в настройках. Для AppImage сначала положите файл на его постоянное место. Если потом переложите, выключите и снова включите эту настройку.

## Обновления

Пока идёт бета, автообновления для Linux не включены. Когда выйдет новая версия, скачайте новый пакет на странице [Releases](https://github.com/TRUE-CONNECT-APP/true-connect/releases) и поставьте его поверх старого той же командой, что в шаге 2. AppImage просто замените новым файлом.

## Как удалить

| Пакет | Команда |
| --- | --- |
| .deb | `sudo apt remove true-connect` |
| .rpm (Fedora) | `sudo dnf remove true-connect` |
| .rpm (openSUSE) | `sudo zypper remove true-connect` |
| Arch | `sudo pacman -R true-connect` |
| AppImage | `./true-connect-linux-x64.AppImage --remove-service`, потом удалите файл |

## Если что-то не так

- **Служба не установилась (AppImage).** Ей нужны systemd, polkit, iproute2 и nftables. На системах вроде Silverblue или SteamOS служба лежит в `/opt`, а её настройки в `/etc`, поэтому в эти папки должна быть возможна запись.
- **Ошибка в приложении.** Запишите код под сообщением (например, `М-01`).

Пишите нам в [Telegram](https://t.me/truevpn_rusbot) или через сайт [true-connect.app](https://true-connect.app). Укажите дистрибутив и его версию, архитектуру (`uname -m`) и какой пакет ставили. Если попросим, пришлите файл из **«Настройки» → «Показать ещё» → «Отчёт для поддержки»**. Ключа в этом файле нет.
