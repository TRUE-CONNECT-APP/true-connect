<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="Icono de la app TRUE CONNECT">
</p>

<h1 align="center">TRUE CONNECT</h1>

<p align="center">
  <b>Conexión segura y cifrado del tráfico de internet con un solo toque.</b><br>
  Para Windows, macOS, Android y Linux.
</p>

<p align="center">
  <a href="https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest"><img alt="Última versión" src="https://img.shields.io/badge/release-0.3.5%20(build%2021)-c6ff2e?style=flat-square"></a>
  <img alt="Windows 10 y 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square">
  <img alt="macOS 13 o posterior" src="https://img.shields.io/badge/macOS-13%2B-555555?style=flat-square">
  <img alt="Android 7.0 o posterior" src="https://img.shields.io/badge/Android-7.0%2B-3ddc84?style=flat-square">
  <img alt="Linux beta" src="https://img.shields.io/badge/Linux-beta-f5a623?style=flat-square">
  <img alt="Licencia propietaria" src="https://img.shields.io/badge/license-proprietary-8b5cf6?style=flat-square">
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.ru.md">Русский</a> ·
  <b>Español</b> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

---

## Qué es TRUE CONNECT

TRUE CONNECT es la app para ordenador y móvil del servicio [TRUE CONNECT](https://true-connect.app). Envía tu tráfico de internet por una conexión cifrada hasta nuestros servidores. Inicias sesión una sola vez con la clave de tu cuenta, pulsas **Connect** y la app se ocupa del resto: elige un servidor rápido, se vuelve a conectar cuando regresa la red y se mantiene actualizada.

En este repositorio publicamos las versiones listas para instalar, las guías de instalación y el registro de cambios. El código fuente no es público.

> La interfaz de la app está en inglés y en ruso. En esta página usamos los nombres de los botones en inglés.

## Funciones

- **Acceso con clave.** Copia la clave desde tu [cuenta](https://true-connect.app/cabinet) o desde el bot de Telegram y pégala en la app. Sin contraseñas que recordar.
- **El mejor servidor, sin pensar.** La app elige un servidor rápido y cambia a otro si deja de responder. También puedes elegir el país tú mismo y marcar tus favoritos.
- **Latencia a la vista.** Cada país muestra su tiempo de respuesta en milisegundos (rápido, normal o lento), medido antes de conectarte.
- **Ruta inteligente.** Algunos sitios rusos pueden abrirse directamente y todo lo demás pasa por la conexión segura. Puedes añadir tus propias excepciones para sitios y, en Android, también para apps.
- **Kill switch.** Si la conexión se corta, el acceso a internet queda cerrado hasta que vuelva. Viene **desactivado** y se activa en los ajustes (Windows, macOS, Android).
- **Conectar al abrir e iniciar con el sistema.** La app puede conectarse nada más abrirse y, en Windows y macOS, arrancar al iniciar sesión. Ambas opciones vienen desactivadas.
- **Límite de dispositivos claro.** Ves cuántas plazas de tu suscripción están ocupadas y, si no queda ninguna, un enlace directo a "My devices".
- **Actualizaciones firmadas.** En Windows, macOS y Android la app busca actualizaciones al abrirse y una vez al día, y comprueba cada actualización antes de instalarla.
- **Códigos de error claros.** Cada pantalla de error muestra un código corto, como `M-01`, y la versión de la app. Así el soporte te ayuda antes.
- **Informe para soporte.** Un registro técnico que puedes guardar en un archivo y enviarnos. Nunca incluye tu clave.

## Capturas

<table>
  <tr>
    <td align="center" width="32%"><img src="docs/images/screen-phone-main.png" alt="Pantalla principal en Android" width="240"></td>
    <td align="center" width="32%"><img src="docs/images/screen-phone-servers.png" alt="Lista de servidores en Android" width="240"></td>
  </tr>
  <tr>
    <td align="center">Pantalla principal</td>
    <td align="center">Servidores y latencia</td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/screen-windows-main.png" alt="TRUE CONNECT en Windows, desconectado" width="49%">
  <img src="docs/images/screen-windows-connected.png" alt="TRUE CONNECT en Windows, conectado" width="49%">
</p>

<p align="center"><sub>Las capturas muestran la interfaz en ruso con datos de ejemplo.</sub></p>

## Descargar

Versión actual: **0.3.5, compilación 21** para Windows. Android, macOS y Linux siguen en la **compilación 19**: no ha cambiado nada. Los enlaces apuntan siempre a la versión más reciente.

| Sistema | Descarga | Requisitos |
| --- | --- | --- |
| **Windows** | [TRUE-CONNECT-windows-x64-setup.exe](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-windows-x64-setup.exe) | Windows 10 u 11, 64 bits (x64) |
| **Android** | [TRUE-CONNECT-android.apk](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-android.apk) | Android 7.0 o posterior |
| **macOS** | [TRUE-CONNECT-macos.dmg](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-macos.dmg) | macOS 13 Ventura o posterior, Intel o Apple silicon (un solo archivo) |
| **Linux x64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.AppImage) | glibc 2.35 o posterior, systemd, polkit, nftables |
| **Linux arm64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.AppImage) | glibc 2.35 o posterior, systemd, polkit, nftables |

Guías paso a paso (en inglés): [Windows](docs/install-windows.md) · [Android](docs/install-android.md) · [macOS](docs/install-macos.md) · [Linux](docs/install-linux.md)

> [!NOTE]
> **Linux está en beta temprana.** Los paquetes se instalan, pero la conexión todavía se está probando en equipos reales y puede no funcionar en todas las distribuciones. La beta de Linux no tiene kill switch y las actualizaciones automáticas para Linux aún no están activadas.

## Primeros pasos

1. **Instala la app.** Descarga el archivo para tu sistema desde la tabla y sigue su guía.
2. **Copia tu clave.** Entra en tu [cuenta](https://true-connect.app/cabinet), abre la sección «Доступы» (Accesos) y pulsa «Скопировать» (Copiar) junto a tu enlace de suscripción. También puedes obtenerla en el [bot de Telegram](https://t.me/truevpn_rusbot).
3. **Conéctate.** Abre TRUE CONNECT, pulsa **Paste**, después **Sign in** y luego el botón grande **Connect**. La primera vez el sistema te pedirá permiso: acéptalo.

## ¿Por qué aparece un aviso del sistema?

La app se descarga desde nuestra web y no desde una tienda, y todavía no tiene una firma de editor de pago. Por eso el sistema es prudente la primera vez:

- **Windows** muestra la ventana azul "Windows protegió su PC". Haz clic en **Más información** y luego en **Ejecutar de todas formas**. Windows también pregunta si quieres permitir que la app haga cambios en el dispositivo, al instalar y cada vez que abres la app. Responde **Sí**.
- **Android** te pide permitir instalaciones desde ese origen y puede mostrar una comprobación de Google Play Protect. Permite la instalación y elige **Instalar de todas formas**.
- **macOS** dice que no puede comprobar el desarrollador. En macOS 13 y 14, haz clic derecho en la app y elige **Abrir**. En macOS 15 o posterior, ve a **Ajustes del Sistema → Privacidad y seguridad** y pulsa **Abrir igualmente**.

Solo hay que hacerlo una vez. Las guías explican cada paso.

## Comprobar la descarga

Cada versión incluye un archivo `SHA256SUMS.txt` con la suma SHA-256 de cada archivo. Compárala con la del archivo que descargaste:

```powershell
# Windows (PowerShell)
Get-FileHash .\TRUE-CONNECT-windows-x64-setup.exe -Algorithm SHA256
```

```sh
# macOS
shasum -a 256 TRUE-CONNECT-macos.dmg

# Linux: comprueba todos los archivos descargados que aparecen en SHA256SUMS.txt
sha256sum --check --ignore-missing SHA256SUMS.txt
```

Si las sumas no coinciden, no instales el archivo. Descárgalo de nuevo o [escríbenos](#soporte).

## Actualizaciones

En Windows, macOS y Android la app busca una versión nueva al abrirse y una vez al día. Para comprobarlo ahora: **Settings → About → Check for updates → Update**.

Antes de instalar, la app verifica la firma digital de la lista de actualizaciones (Ed25519) y la suma SHA-256 del archivo descargado.

- **Windows:** la actualización se instala sola. La ventana se cierra y vuelve a abrirse en un minuto, más o menos.
- **Android:** se abre el instalador del sistema. La primera vez, permite que TRUE CONNECT instale apps.
- **macOS:** la app abre la nueva imagen de disco. Cierra TRUE CONNECT (Cmd+Q), arrastra el icono a Aplicaciones y elige **Reemplazar**.
- **Linux beta:** descarga el paquete nuevo desde [Releases](https://github.com/TRUE-CONNECT-APP/true-connect/releases) e instálalo encima del anterior.

## Privacidad y seguridad

- **Tu clave se guarda cifrada:** en Android Keystore en Android, con DPAPI en Windows y, en macOS, en un archivo cifrado vinculado a tu Mac y a tu usuario.
- **Qué envía la app a nuestra web** para comprobar tu suscripción y el número de dispositivos: la versión de la app, el nombre del sistema operativo y un identificador del dispositivo.
- **El informe para soporte nunca incluye tu clave.** Tú decides si lo envías.
- **El servicio en segundo plano de macOS** solo registra códigos de eventos, sin direcciones.
- Nuestra [política de privacidad](https://true-connect.app/dokumenty/privacy) (en ruso) explica qué guardamos y qué no. Indica que no supervisamos el contenido del tráfico que pasa por el servicio.

¿Has encontrado un problema de seguridad? Consulta [SECURITY.md](SECURITY.md).

## Soporte

- Web: [true-connect.app](https://true-connect.app)
- Tu cuenta (suscripción, dispositivos, clave): [true-connect.app/cabinet](https://true-connect.app/cabinet)
- Telegram: [nuestro bot](https://t.me/truevpn_rusbot)

Cuando nos escribas, incluye:

1. Tu sistema y la versión de la app (aparece bajo cualquier error y en **Settings → About**).
2. El código que aparece bajo el error, por ejemplo `M-01`, o una captura de pantalla.
3. Si te lo pedimos, el archivo de **Settings → Show more → Report for support**.

No compartas tu clave con desconocidos ni la muestres en capturas: con ella cualquiera puede usar tu suscripción.

## Cambios

Consulta [CHANGELOG.md](CHANGELOG.md).

## Licencia

Copyright © 2026 TRUE CONNECT. Todos los derechos reservados. Software propietario; consulta [LICENSE](LICENSE).

La app incluye componentes de terceros con sus propias licencias, entre ellos Xray-core, libXray, Wintun y las fuentes Noto Color Emoji, Golos Text, Unbounded y Roboto.
