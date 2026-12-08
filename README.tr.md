<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="TRUE CONNECT uygulama simgesi">
</p>

<h1 align="center">TRUE CONNECT</h1>

<p align="center">
  <b>Tek dokunuşla güvenli bağlantı ve şifreli internet trafiği.</b><br>
  Windows, macOS, Android ve Linux için.
</p>

<p align="center">
  <a href="https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest"><img alt="Son sürüm" src="https://img.shields.io/badge/release-0.3.5%20(build%2021)-c6ff2e?style=flat-square"></a>
  <img alt="Windows 10 ve 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square">
  <img alt="macOS 13 ve üzeri" src="https://img.shields.io/badge/macOS-13%2B-555555?style=flat-square">
  <img alt="Android 7.0 ve üzeri" src="https://img.shields.io/badge/Android-7.0%2B-3ddc84?style=flat-square">
  <img alt="Linux beta" src="https://img.shields.io/badge/Linux-beta-f5a623?style=flat-square">
  <img alt="Tescilli lisans" src="https://img.shields.io/badge/license-proprietary-8b5cf6?style=flat-square">
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <b>Türkçe</b> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

---

## TRUE CONNECT nedir?

TRUE CONNECT, [TRUE CONNECT](https://true-connect.app) hizmetinin bilgisayar ve telefon uygulamasıdır. İnternet trafiğinizi sunucularımıza giden şifreli bir bağlantı üzerinden iletir. Hesabınızdaki anahtarla bir kez giriş yapar, **Connect** düğmesine basarsınız; gerisini uygulama halleder: hızlı bir sunucu seçer, ağ geri geldiğinde yeniden bağlanır ve kendini güncel tutar.

Bu depoda kuruluma hazır sürümleri, kurulum kılavuzlarını ve değişiklik günlüğünü yayımlıyoruz. Kaynak kodu herkese açık değildir.

> Uygulamanın arayüzü İngilizce ve Rusçadır. Bu sayfada düğmelerin İngilizce adlarını kullanıyoruz.

## Özellikler

- **Anahtarla giriş.** Anahtarı [hesabınızdan](https://true-connect.app/cabinet) ya da Telegram botundan kopyalayıp uygulamaya yapıştırın. Hatırlamanız gereken bir şifre yok.
- **En iyi sunucu otomatik.** Uygulama hızlı bir sunucu seçer, yanıt vermeyi bırakırsa başka birine geçer. Ülkeyi kendiniz de seçebilir, favorilerinizi işaretleyebilirsiniz.
- **Gecikme bir bakışta.** Her ülke için yanıt süresi milisaniye olarak ve hızlı, orta ya da yavaş etiketiyle gösterilir. Ölçüm bağlanmadan önce yapılır.
- **Akıllı rota.** Bazı Rus siteleri doğrudan açılabilir, geri kalan her şey güvenli bağlantıdan geçer. Siteler için, Android'de ise uygulamalar için de kendi istisnalarınızı ekleyebilirsiniz.
- **Kill switch.** Bağlantı koparsa internet erişimi bağlantı geri gelene kadar kapalı kalır. Varsayılan olarak **kapalıdır**, Ayarlar'dan açılabilir (Windows, macOS, Android).
- **Açılışta bağlan, sistemle başlat.** Uygulama açılır açılmaz bağlanabilir; Windows ve macOS'ta oturum açtığınızda da başlayabilir. İkisi de varsayılan olarak kapalıdır.
- **Cihaz sınırı net.** Aboneliğinizin kaç cihaz yerinin dolu olduğunu görürsünüz. Hepsi doluysa "My devices" bağlantısı sizi doğrudan oraya götürür.
- **İmzalı güncellemeler.** Windows, macOS ve Android'de uygulama açılışta ve günde bir kez güncelleme arar, her güncellemeyi kurmadan önce doğrular.
- **Anlaşılır hata kodları.** Her hata ekranında `M-01` gibi kısa bir kod ve uygulama sürümü görünür. Böylece destek ekibi daha hızlı yardım eder.
- **Destek raporu.** Dosyaya kaydedip bize gönderebileceğiniz teknik bir kayıt. Anahtarınız asla içinde yer almaz.

## Ekran görüntüleri

<table>
  <tr>
    <td align="center" width="32%"><img src="docs/images/screen-phone-main.png" alt="Android'de ana ekran" width="240"></td>
    <td align="center" width="32%"><img src="docs/images/screen-phone-servers.png" alt="Android'de sunucu listesi" width="240"></td>
  </tr>
  <tr>
    <td align="center">Ana ekran</td>
    <td align="center">Sunucular ve gecikme</td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/screen-windows-main.png" alt="Windows'ta TRUE CONNECT, bağlı değil" width="49%">
  <img src="docs/images/screen-windows-connected.png" alt="Windows'ta TRUE CONNECT, bağlı" width="49%">
</p>

<p align="center"><sub>Ekran görüntüleri Rusça arayüzü ve örnek verileri gösterir.</sub></p>

## İndir

Güncel sürüm: Windows için **0.3.5, derleme 21**. Android, macOS ve Linux **derleme 19**'da kalıyor: bunlarda bir şey değişmedi. Bağlantılar her zaman en yeni sürüme gider.

| Sistem | İndir | Gereksinimler |
| --- | --- | --- |
| **Windows** | [TRUE-CONNECT-windows-x64-setup.exe](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-windows-x64-setup.exe) | Windows 10 veya 11, 64 bit (x64) |
| **Android** | [TRUE-CONNECT-android.apk](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-android.apk) | Android 7.0 ve üzeri |
| **macOS** | [TRUE-CONNECT-macos.dmg](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/TRUE-CONNECT-macos.dmg) | macOS 13 Ventura ve üzeri, Intel veya Apple silicon (ikisi için tek dosya) |
| **Linux x64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-x64.AppImage) | glibc 2.35 ve üzeri, systemd, polkit, nftables |
| **Linux arm64** `beta` | [.deb](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.deb) · [.rpm](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.rpm) · [.pkg.tar.zst](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.pkg.tar.zst) · [.AppImage](https://github.com/TRUE-CONNECT-APP/true-connect/releases/latest/download/true-connect-linux-arm64.AppImage) | glibc 2.35 ve üzeri, systemd, polkit, nftables |

Adım adım kılavuzlar (İngilizce): [Windows](docs/install-windows.md) · [Android](docs/install-android.md) · [macOS](docs/install-macos.md) · [Linux](docs/install-linux.md)

> [!NOTE]
> **Linux erken beta aşamasındadır.** Paketler kuruluyor, ancak bağlantı gerçek sistemlerde hâlâ test ediliyor ve her dağıtımda çalışmayabilir. Linux betasında kill switch yok; Linux için otomatik güncellemeler de henüz açılmadı.

## Hızlı başlangıç

1. **Uygulamayı kurun.** Tablodan sisteminize uygun dosyayı indirin ve ilgili kılavuzu izleyin.
2. **Anahtarınızı kopyalayın.** [Hesabınıza](https://true-connect.app/cabinet) girin, «Доступы» (Erişimler) bölümünü açın ve abonelik bağlantınızın yanındaki «Скопировать» (Kopyala) düğmesine basın. Anahtarı [Telegram botundan](https://t.me/truevpn_rusbot) da alabilirsiniz.
3. **Bağlanın.** TRUE CONNECT'i açın, **Paste**, ardından **Sign in**, sonra da büyük **Connect** düğmesine basın. İlk seferde sistem izin isteyecek; izin verin.

## Sistemim neden uyarı gösteriyor?

Uygulama bir uygulama mağazasından değil, doğrudan bizden indiriliyor ve henüz ücretli bir yayıncı imzası yok. Bu yüzden sistem ilk seferde temkinli davranır:

- **Windows** mavi bir "Windows bilgisayarınızı korudu" penceresi gösterir. **Ek bilgi**'ye, ardından **Yine de çalıştır**'a tıklayın. Windows ayrıca kurulumda ve uygulamayı her açtığınızda, uygulamanın cihazınızda değişiklik yapmasına izin verip vermediğinizi sorar. **Evet**'e tıklayın.
- **Android** bu kaynaktan yüklemeye izin vermenizi ister ve Google Play Protect denetimi gösterebilir. Yüklemeye izin verin ve **Yine de yükle**'yi seçin.
- **macOS** geliştiricinin doğrulanamadığını söyler. macOS 13 ve 14'te uygulamaya sağ tıklayıp **Aç**'ı seçin. macOS 15 ve sonrasında **Sistem Ayarları → Gizlilik ve Güvenlik** bölümüne gidip **Yine de Aç**'a tıklayın.

Bunu yalnızca bir kez yapmanız gerekir. Kılavuzlar her adımı gösterir.

## İndirdiğiniz dosyayı doğrulayın

Her sürümde, her dosyanın SHA-256 sağlama toplamını içeren bir `SHA256SUMS.txt` dosyası bulunur. Bunu indirdiğiniz dosyanın sağlama toplamıyla karşılaştırın:

```powershell
# Windows (PowerShell)
Get-FileHash .\TRUE-CONNECT-windows-x64-setup.exe -Algorithm SHA256
```

```sh
# macOS
shasum -a 256 TRUE-CONNECT-macos.dmg

# Linux: SHA256SUMS.txt içindeki indirilmiş tüm dosyaları denetler
sha256sum --check --ignore-missing SHA256SUMS.txt
```

Sağlama toplamları eşleşmiyorsa dosyayı kurmayın. Yeniden indirin ya da [bize yazın](#destek).

## Güncellemeler

Windows, macOS ve Android'de uygulama açılışta ve günde bir kez yeni sürüm arar. Hemen denetlemek için: **Settings → About → Check for updates → Update**.

Uygulama, kurulumdan önce güncelleme listesinin dijital imzasını (Ed25519) ve indirilen dosyanın SHA-256 sağlama toplamını doğrular.

- **Windows:** Güncelleme kendiliğinden kurulur. Pencere kapanır ve yaklaşık bir dakika sonra yeniden açılır.
- **Android:** Sistemin yükleyicisi açılır. İlk seferde TRUE CONNECT'in uygulama yüklemesine izin verin.
- **macOS:** Uygulama yeni disk görüntüsünü açar. TRUE CONNECT'ten çıkın (Cmd+Q), simgeyi Uygulamalar klasörüne sürükleyin ve **Değiştir**'i seçin.
- **Linux beta:** Yeni paketi [Releases](https://github.com/TRUE-CONNECT-APP/true-connect/releases) sayfasından indirip eskisinin üzerine kurun.

## Gizlilik ve güvenlik

- **Anahtarınız şifreli saklanır:** Android'de Android Keystore'da, Windows'ta DPAPI ile, macOS'ta ise Mac'inize ve kullanıcı hesabınıza bağlı şifreli bir dosyada.
- **Uygulamanın sitemize gönderdikleri** (aboneliğinizi ve cihaz sayınızı denetlemek için): uygulama sürümü, işletim sisteminin adı ve bir cihaz kimliği.
- **Destek raporunda anahtarınız asla yer almaz.** Göndermek size kalmış.
- **macOS'taki arka plan hizmeti** yalnızca olay kodlarını kaydeder, adres kaydetmez.
- [Gizlilik politikamız](https://true-connect.app/dokumenty/privacy) (Rusça) neyi sakladığımızı ve neyi saklamadığımızı açıklar. Politikada, hizmetten geçen trafiğin içeriğini izlemediğimiz de belirtilir.

Bir güvenlik sorunu mu buldunuz? [SECURITY.md](SECURITY.md) dosyasına bakın.

## Destek

- Web sitesi: [true-connect.app](https://true-connect.app)
- Hesabınız (abonelik, cihazlar, anahtar): [true-connect.app/cabinet](https://true-connect.app/cabinet)
- Telegram: [botumuz](https://t.me/truevpn_rusbot)

Bize yazarken lütfen şunları ekleyin:

1. Sisteminiz ve uygulama sürümü (her hatanın altında ve **Settings → About** bölümünde yazar).
2. Hatanın altındaki kod, örneğin `M-01`, ya da bir ekran görüntüsü.
3. İstersek: **Settings → Show more → Report for support** ile kaydedilen dosya.

Anahtarınızı yabancılarla paylaşmayın ve ekran görüntülerinde göstermeyin: Anahtara sahip olan herkes aboneliğinizi kullanabilir.

## Değişiklikler

[CHANGELOG.md](CHANGELOG.md) dosyasına bakın.

## Lisans

Telif hakkı © 2026 TRUE CONNECT. Tüm hakları saklıdır. Tescilli yazılımdır; ayrıntılar için [LICENSE](LICENSE).

Uygulama, kendi lisanslarına tabi üçüncü taraf bileşenler içerir; bunlar arasında Xray-core, libXray, Wintun ile Noto Color Emoji, Golos Text, Unbounded ve Roboto yazı tipleri vardır.
