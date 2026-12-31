# FlashNAS Releases

FlashNAS, evinizdeki bilgisayarı bir NAS cihazına dönüştürür. iPhone veya Android telefonunuzdan dosyaları yönetebilir, albümlere göz atabilir, müzik ve video oynatabilir, fotoğraf ve videoları yedekleyebilirsiniz. Ağ paylaşımlarını, eşitlemeyi ve kameraları da yönetebilirsiniz. Dosyalar bilgisayarınızda seçtiğiniz klasöre kaydedilir.

**[En son sürüm](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Resmî site](https://flashnas.tech/tr/) · [Eğitim videoları](https://flashnas.tech/tr/tutorials/)

<p align="center"><a href="https://flashnas.tech/tr/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <strong>Türkçe</strong> · <a href="README.uk.md">Українська</a></p>

## İndirme ve kurulum · v5.0.7

| Cihaz | Kurulum dosyası | Ek indirme | Toplam | Açılmış boyut |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Yalnızca Apple çipli Mac modelleri içindir. Intel işlemcili Mac sürümü yoktur. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 önerilir<br>Windows 10 uyumluluğu doğrulanmadı | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 kurulum betiği · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(önerilen)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **App Store’da yayımlanma süreci devam ediyor.** | — | — | — |

Açılmış boyut yalnızca program dosyalarını kapsar. Gerçek disk kullanımı değişebilir.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Disk görüntüsünü açıp FlashNAS’ı Uygulamalar’a sürükleyin. Uygulama imzalıdır ve Apple tarafından onaylanmıştır.
- **Windows** — İmzasız kurulum dosyasını çalıştırmadan önce SHA-256 değerini doğrulayın.
- **Android** — APK dosyasını açıp Yükle’ye dokunun.

Sunucu hazır olduğunda aynı ev ağında uygulamayla indirme kodunu değil, bağlantı QR kodunu tarayın. İlk yönetici hesabını oluşturun. Güncellemeleri sunucudaki Yazılım güncellemeleri bölümünden veya Android uygulamasından kontrol edin.

### Edge indirmeyi engelledi mi veya Windows bir uyarı mı gösterdi?

![Edge indirmeyi engelledi mi veya Windows bir uyarı mı gösterdi?](../windows-install-5.0.7.png)

1. Bu yükleyici dijital olarak imzalanmamıştır. Edge’de Ctrl+J tuşlarına basıp dosyayla ilgili uyarıyı okuyun. Yalnızca dosyayı bu sürümden indirdiyseniz ve tek uyarı dosyanın sık indirilmediğiyle ilgiliyse Diğer seçenekler → Sakla → Daha fazla göster → Yine de sakla yolunu izleyin. SmartScreen açık kalsın.
2. İndirme klasöründe PowerShell’i açın ve bu denetimi çalıştırın. Sonuç `True` değilse, bir tehdit bildirilirse veya yöneticiniz dosyayı engelliyorsa durun.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Doğruladığınız dosya için yalnızca bilinmeyen yayımcı uyarısı çıkarsa Ek bilgi’yi seçin ve varsa Yine de çalıştır’a tıklayın.

[Windows yükleyicisini yeniden indir](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### Windows’ta kamera görüntüsü yok mu?

Oynatmayı başlatın. Görev Yöneticisi → Ayrıntılar bölümünde `go2rtc.exe` dosyasına sağ tıklayıp Dosya konumunu aç’ı seçin. Windows Güvenliği → Güvenlik duvarı ve ağ koruması → Bir uygulamaya güvenlik duvarı üzerinden izin ver → Ayarları değiştir bölümünde tam olarak bu dosyayı seçin. Listede yoksa Başka bir uygulamaya izin ver’i kullanın. Güvendiğiniz bir ev ağında yalnızca Özel seçeneğini işaretleyin. Aynı Wi-Fi ağında yeniden deneyin.

### Debian 13 (Trixie) · ARM64

**Kurulumdan önce** — Sistemi systemd ile başlatın. Temel araçlar eksikse komutları root olarak (`su -`) çalıştırın veya her komutun başına `sudo` ekleyin. Araçlar kuruluysa bu adımı atlayın.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Gerektiğinde otomatik kurulum veya onarım (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

APT başarısız olursa belirtilen günlüğü inceleyin, paket sorununu giderin ve aynı betik komutunu yeniden çalıştırın. `/var/log/flashnas-apt-*.log`

**Çevrimiçi · yalnızca betik · önerilen**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Yerel · iki dosya aynı klasörde**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

Betik gerekirse kurulum dosyasını indirir ve doğrular. Her iki yöntemde de betik, FFmpeg gibi eksik medya araçlarını APT ile kurar. `.run` dosyasını tek başına çalıştırırsanız eksik araç olduğunda kurulum durur. Yeni kurulumda sunucu root olarak çalışır.

### Medya araçları ve üçüncü taraf lisansları

| Bileşen | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Video işleme · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Fotoğraf meta verileri · ExifTool | 8.98 MB | 10.90 MB | APT |
| Görüntü dönüştürme | sips | ImageMagick · 12.29 MB | APT |
| Üçüncü taraf lisansları | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac ve Windows lisansları kurulumda indirir. Debian kurulum paketinde bu belgeler bulunur. FlashNAS gerektiğinde üç sistemde de belgeleri günceller.

### İsteğe bağlı indirmeler

| Özellik | Bileşen | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Dosya eşitleme | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Canlı kamera görüntüsü ve kayıt | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Uzaktan indirme işlemlerini yürütme | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Uzaktan erişim / doğrudan P2P | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Uzaktan erişim | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Uzaktan erişim | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Uzaktan erişim | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Ara sıra erişim için Çin ana karasında ZeroNews, diğer bölgelerde ngrok önerilir. Büyük dosyalarda önce doğrudan Tailcat bağlantısını deneyin.

Cloudflare Tunnel ve alan adını kendiniz yapılandırıp HTTPS adresini özel adres olarak ekleyin. Uygulamada Cloudflare yapılandırma ekranı yoktur.

Ortak bileşenler bir kez indirilir.

## Özellikler

✓ Desteklenir · △ Koşullar geçerlidir

| NAS sunucusu özellikleri | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS sunucusu | ✓ | ✓ | ✓ |
| Fotoğraf ve video yedeklerini alma | ✓ | ✓ | ✓ |
| Albüm ve dosya depolama | ✓ | ✓ | ✓ |
| Tam metin dizini oluşturma | ✓ | ✓ | ✓ |
| Dosya eşitleme | ✓ | ✓ | ✓ |
| Birden fazla kullanıcı ve aile paylaşımı | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Uzaktan indirme işlemlerini yürütme | ✓ | ✓ | ✓ |
| Canlı kamera görüntüsü ve kayıt | ✓ | ✓ | ✓ |
| Uzaktan erişim / doğrudan P2P | △ | △ | △ |

| Uygulama özellikleri | Android | iOS |
| --- | :---: | :---: |
| Otomatik fotoğraf ve video yedekleme | ✓ | △ |
| Albüm yönetimi | ✓ | ✓ |
| Oynatma hızı ve video uyumluluğu | ✓ | ✓ |
| Dosya yönetimi | ✓ | ✓ |
| Tam metin arama | ✓ | ✓ |
| Çevrimdışı görüntüleme | ✓ | ✓ |
| Dosya eşitleme | ✓ | △ |
| Birden fazla kullanıcı ve aile paylaşımı | ✓ | ✓ |
| NAS cihazları ve hesaplar arasında geçiş | ✓ | ✓ |
| NAS üzerinde indirme başlatma | ✓ | ✓ |
| Canlı kamera görüntüsü ve kayıt oynatma | ✓ | ✓ |
| Uzaktan erişim / doğrudan P2P | △ | △ |

**Fotoğraflarınızı ve videolarınızı hemen açın** Android Motion Photos çekimlerini iPhone’da, iPhone Live Photos çekimlerini Android’de oynatın. Oynatma hızını siz belirleyin. FlashNAS daha akıcı oynatma için videoyu cihazınıza uyarlar. Açık klasörü tek dokunuşla albüme dönüştürün.

**△ iPhone’da yedekleme ve eşitleme** Arka planda ne zaman yedekleme yapılacağını iOS belirler. Dosya eşitleme arka planda duraklar ve uygulamayı yeniden açtığınızda devam eder. Her iki platformda da eşitlenecek klasörlere okuma ve yazma izni verin.

**△ Windows dosya paylaşımı** Windows dosya paylaşımı 445 numaralı bağlantı noktasını kullanıyorsa FlashNAS SMB hizmeti kullanılamaz. WebDAV çalışmaya devam eder.

**△ P2P** Uygulama önce yerel ağı, sonra etkinse Tailcat’i dener. Tailcat doğrudan P2P bağlantısına öncelik verir ve şifreli trafiği herkese açık bir DERP sunucusu üzerinden iletebilir. Gerekirse uygulama ayarladığınız diğer bağlantılara otomatik olarak geçer. NAS çevrimiçi kalmalıdır. Yönetici P2P’yi etkinleştirdikten sonra evdeki Wi-Fi ağından bir kez oturum açın veya güvenilir bir kaynaktan tam bağlantı kodunu içe aktarın. Doğrudan IPv6 için iki ağın birbirine erişebilmesi gerekir.

<details>
<summary>Bileşen · Kaynak · Lisans</summary>

| Bileşen | Kaynak | Lisans |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 yama](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Resmî indirme · zeronews.cc](https://zeronews.cc/download) | [Ticari · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Resmî indirme · bin.ngrok.com](https://ngrok.com/download) | [Ticari · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

Windows’ta FlashNAS, Gyan tarafından dağıtılan FFmpeg ve FFprobe dosyalarını değiştirmeden kullanır. ImageMagick için eklenen `vcomp140.dll`, Microsoft x64 çalışma zamanı paketindeki dosyayla bayt bayt aynıdır.

</details>

<a name="development"></a>
<a name="license"></a>

## Mobil uygulamanın kaynak kodu ve lisansı

Mobil uygulamanın kaynak kodu [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) lisansıyla sunulur. Ana makine yazılımı ayrı olarak lisanslanır.

[Üçüncü taraf yazılımlar ve lisanslar](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
