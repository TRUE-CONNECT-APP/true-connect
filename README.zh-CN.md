<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="TRUE CONNECT 应用图标">
</p>

<h1 align="center">TRUE CONNECT</h1>

<p align="center">
  <b>一键开启安全连接，加密你的互联网流量。</b><br>
  支持 Windows、macOS、Android 和 Linux。
</p>

<p align="center">
  <a href="https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest"><img alt="最新版本" src="https://img.shields.io/badge/release-0.3.5%20(build%2021)-c6ff2e?style=flat-square"></a>
  <img alt="Windows 10 和 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square">
  <img alt="macOS 13 及以上" src="https://img.shields.io/badge/macOS-13%2B-555555?style=flat-square">
  <img alt="Android 7.0 及以上" src="https://img.shields.io/badge/Android-7.0%2B-3ddc84?style=flat-square">
  <img alt="Linux 测试版" src="https://img.shields.io/badge/Linux-beta-f5a623?style=flat-square">
  <img alt="专有许可" src="https://img.shields.io/badge/license-proprietary-8b5cf6?style=flat-square">
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <b>简体中文</b>
</p>

---

## TRUE CONNECT 是什么

TRUE CONNECT 是 [TRUE CONNECT](https://true-connect.app) 服务的电脑和手机客户端。它通过一条加密连接，把你的互联网流量送到我们的服务器。你只需用账户里的密钥登录一次，然后点 **Connect**，其余的交给应用：自动挑选速度快的服务器，网络恢复后自动重连，并且自己保持更新。

本仓库用于发布可直接安装的版本、安装指南和更新日志。源代码不公开。

> 应用界面提供英文和俄文。本页提到的按钮均使用英文名称。

## 功能

- **用密钥登录。** 从你的[账户](https://true-connect.app/cabinet)或 Telegram 机器人复制密钥，粘贴到应用里即可，无需记密码。
- **自动选择最佳服务器。** 应用会挑一台速度快的服务器；如果它不再响应，就自动换一台。你也可以自己选国家，并把常用的标为收藏。
- **延迟一目了然。** 每个国家都显示以毫秒计的响应时间，并标注快、中、慢。测量在连接之前完成。
- **智能路由。** 部分俄罗斯网站可以直接打开，其余流量都走安全连接。你可以为网站添加自己的例外；在 Android 上还可以为应用添加。
- **断线保护（Kill switch）。** 连接中断时，互联网访问会保持关闭，直到连接恢复。该功能**默认关闭**，可在设置中开启（Windows、macOS、Android）。
- **启动时连接、开机自启。** 应用可以一打开就自动连接；在 Windows 和 macOS 上还可以在登录系统时自动启动。两项默认都关闭。
- **设备数量清清楚楚。** 你能看到订阅的设备名额用了几个；名额用完时，"My devices" 链接会直接带你过去处理。
- **带签名的自动更新。** 在 Windows、macOS 和 Android 上，应用会在启动时和每天一次检查更新，每个更新在安装前都会经过校验。
- **清晰的错误代码。** 每个错误界面都会显示一个简短代码（如 `M-01`）和应用版本，方便客服更快帮你解决。
- **客服报告。** 一份可以保存为文件并发给我们的技术日志，里面绝不包含你的密钥。

## 截图

<table>
  <tr>
    <td align="center" width="32%"><img src="docs/images/screen-phone-main.png" alt="Android 主界面" width="240"></td>
    <td align="center" width="32%"><img src="docs/images/screen-phone-servers.png" alt="Android 服务器列表" width="240"></td>
  </tr>
  <tr>
    <td align="center">主界面</td>
    <td align="center">服务器与延迟</td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/screen-windows-main.png" alt="Windows 上的 TRUE CONNECT，未连接" width="49%">
  <img src="docs/images/screen-windows-connected.png" alt="Windows 上的 TRUE CONNECT，已连接" width="49%">
</p>

<p align="center"><sub>截图为俄文界面，数据仅为示例。</sub></p>

## 下载

当前版本：Windows 为 **0.3.5（构建 21）**。Android、macOS 和 Linux 仍为 **构建 19**，没有变化。下面的链接始终指向最新版本。

| 系统 | 下载 | 要求 |
| --- | --- | --- |
| **Windows** | [TRUE-CONNECT-windows-x64-setup.exe](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-windows-x64-setup.exe) | Windows 10 或 11，64 位（x64） |
| **Android** | [TRUE-CONNECT-android.apk](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-android.apk) | Android 7.0 及以上 |
| **macOS** | [TRUE-CONNECT-macos.dmg](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-macos.dmg) | macOS 13 Ventura 及以上，Intel 或 Apple 芯片（同一个文件） |
| **Linux x64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.AppImage) | glibc 2.35 及以上，systemd、polkit、nftables |
| **Linux arm64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.AppImage) | glibc 2.35 及以上，systemd、polkit、nftables |

分步安装指南（英文）：[Windows](docs/install-windows.md) · [Android](docs/install-android.md) · [macOS](docs/install-macos.md) · [Linux](docs/install-linux.md)

> [!NOTE]
> **Linux 版仍处于早期测试阶段。** 安装包可以正常安装，但连接功能仍在真实系统上测试，未必能在所有发行版上使用。Linux 测试版没有断线保护，Linux 的自动更新也尚未开启。

## 快速上手

1. **安装应用。** 从上表下载适合你系统的文件，并按照对应的指南操作。
2. **复制密钥。** 登录你的[账户](https://true-connect.app/cabinet)，打开「Доступы」（访问）栏目，点击订阅链接旁边的「Скопировать」（复制）。也可以通过 [Telegram 机器人](https://t.me/truevpn_rusbot)获取密钥。
3. **连接。** 打开 TRUE CONNECT，依次点 **Paste**、**Sign in**，再点大大的 **Connect** 按钮。第一次使用时系统会请求权限，请允许。

## 为什么系统会弹出警告？

应用是从我们这里直接下载的，不来自应用商店，也暂时没有付费的发布者签名，所以系统第一次会比较谨慎：

- **Windows** 会弹出蓝色窗口"Windows 已保护你的电脑"。点 **更多信息**，再点 **仍要运行**。安装时以及每次启动应用时，Windows 还会询问是否允许此应用对你的设备进行更改，点 **是**。
- **Android** 会请你允许安装来自此来源的应用，还可能出现 Google Play 保护机制的检查。允许安装，然后选择 **仍然安装**。
- **macOS** 会提示无法验证开发者。在 macOS 13 和 14 上，右键点击应用并选择 **打开**。在 macOS 15 及以上版本，前往 **系统设置 → 隐私与安全性**，点击 **仍要打开**。

这些操作只需做一次。每份指南都写明了每一步。

## 校验下载的文件

每个版本都附带一个 `SHA256SUMS.txt` 文件，列出每个文件的 SHA-256 校验值。请把它和你下载的文件的校验值对比：

```powershell
# Windows（PowerShell）
Get-FileHash .\TRUE-CONNECT-windows-x64-setup.exe -Algorithm SHA256
```

```sh
# macOS
shasum -a 256 TRUE-CONNECT-macos.dmg

# Linux：校验 SHA256SUMS.txt 中列出的所有已下载文件
sha256sum --check --ignore-missing SHA256SUMS.txt
```

如果校验值不一致，请不要安装该文件。重新下载，或[联系我们](#支持)。

## 更新

在 Windows、macOS 和 Android 上，应用会在启动时和每天一次检查新版本。想立刻检查：**Settings → About → Check for updates → Update**。

安装更新之前，应用会校验更新列表的数字签名（Ed25519）以及所下载文件的 SHA-256 校验值。

- **Windows：** 更新会自动安装。窗口会关闭，大约一分钟后重新打开。
- **Android：** 会打开系统安装程序。第一次需要允许 TRUE CONNECT 安装应用。
- **macOS：** 应用会打开新的磁盘映像。退出 TRUE CONNECT（Cmd+Q），把图标拖到"应用程序"，然后选择 **替换**。
- **Linux 测试版：** 在 [Releases](https://github.com/TRUE-CONNECT-APP/true-connect/releases) 页面下载新的安装包，直接覆盖安装。

## 隐私与安全

- **密钥加密保存：** Android 上存放在 Android Keystore，Windows 上使用 DPAPI，macOS 上保存在与你的 Mac 和用户账户绑定的加密文件中。
- **应用发送到我们网站的内容**（用于检查订阅和设备数量）：应用版本、操作系统名称和一个设备标识。
- **客服报告绝不包含你的密钥。** 是否发送由你决定。
- **macOS 后台服务**只记录事件代码，不记录地址。
- 我们的[隐私政策](https://true-connect.app/dokumenty/privacy)（俄文）说明了我们保存什么、不保存什么，并写明我们不监控通过本服务传输的流量内容。

发现了安全问题？请查看 [SECURITY.md](SECURITY.md)。

## 支持

- 网站：[true-connect.app](https://true-connect.app)
- 你的账户（订阅、设备、密钥）：[true-connect.app/cabinet](https://true-connect.app/cabinet)
- Telegram：[我们的机器人](https://t.me/truevpn_rusbot)

联系我们时，请附上：

1. 你的系统和应用版本（显示在每个错误下方，也可以在 **Settings → About** 中找到）。
2. 错误下方的代码，例如 `M-01`，或者一张截图。
3. 如果我们需要：通过 **Settings → Show more → Report for support** 保存的文件。

不要把密钥告诉陌生人，也不要让它出现在截图里：任何拿到密钥的人都能使用你的订阅。

## 更新日志

请查看 [CHANGELOG.md](CHANGELOG.md)。

## 许可

版权所有 © 2026 TRUE CONNECT。保留所有权利。本软件为专有软件，详见 [LICENSE](LICENSE)。

应用中包含遵循各自许可的第三方组件，其中包括 Xray-core、libXray、Wintun，以及 Noto Color Emoji、Golos Text、Unbounded 和 Roboto 字体。
