# FlashNAS Releases

FlashNAS, evinizdeki bilgisayarı bir NAS cihazına dönüştürür. iPhone veya Android telefonunuzdan dosyaları yönetebilir, albümlere göz atabilir, müzik ve video oynatabilir, fotoğraf ve videoları yedekleyebilirsiniz. Ağ paylaşımlarını, eşitlemeyi ve kameraları da yönetebilirsiniz. Dosyalar bilgisayarınızda seçtiğiniz klasöre kaydedilir.

<a name="install"></a>

**[İndir](https://flashnas.tech/tr/download/)** · [Resmî site](https://flashnas.tech/tr/) · [▶ FlashNAS tanıtım videosunu izleyin](https://flashnas.tech/tr/#overview) · [Eğitim videoları](https://flashnas.tech/tr/tutorials/)

<p align="center"><a href="https://flashnas.tech/tr/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <strong>Türkçe</strong> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## İndirme ve doğrulama

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

GitHub Releases üzerinden işletim sisteminize ve işlemci mimarinize uygun dosyayı seçin. İndirdikten sonra dosyanın SHA-256 sağlama toplamını aynı sürümün bildirim dosyasındaki değerle karşılaştırın. Değerler eşleşmiyorsa dosyayı kurmayın.

| Platform | Kurulum dosyaları · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

Aşağıdaki komutlarda `FILE` yerine indirdiğiniz dosyanın adını yazın.

```sh
# macOS
shasum -a 256 "FILE"

# Linux
sha256sum "FILE"
```

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "FILE"
```

**Debian 13 · ARM64**

```bash
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

<details>
<summary>Önceki sürümler · 2026-12-28</summary>

### Önceki sürümler · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Mobil uygulamanın kaynak kodu ve lisansı

Mobil uygulamanın kaynak kodu AGPL-3.0-only lisansıyla sunulur. Ana makine yazılımı ayrı olarak lisanslanır.

Resmî mobil kurulum paketleri ve yerel derlemeler, istemcinin aynı eksiksiz kaynak kodunu kullanır. Belirli bir sürümü derlemek için ilgili etikete geçin ve etiketteki yönergeleri izleyin.

**Uygulama imzalama** Depoda resmî sürümlerin imza anahtarları veya sertifikaları bulunmaz. Uygulamayı yüklemeden önce kendi imzalama bilgilerinizle imzalayın. Android’de yüklü uygulamayı güncellemek için uyumlu bir imza gerekir. Fiziksel bir iOS cihazına yükleme yapmak için ayrıca eşleşen bir provizyon profili gerekir.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
