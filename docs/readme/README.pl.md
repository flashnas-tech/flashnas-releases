# FlashNAS Releases

FlashNAS zamienia domowy komputer w serwer NAS. Na iPhonie lub telefonie z Androidem możesz zarządzać plikami, przeglądać albumy, odtwarzać muzykę i filmy, tworzyć kopie zapasowe zdjęć i filmów oraz zarządzać udziałami sieciowymi, synchronizacją i kamerami. Pliki trafiają do wybranego folderu na komputerze.

<a name="install"></a>

**[Pobierz](https://flashnas.tech/pl/download/)** · [Oficjalna strona](https://flashnas.tech/pl/) · [▶ Obejrzyj film o FlashNAS](https://flashnas.tech/pl/#overview) · [Poradniki wideo](https://flashnas.tech/pl/tutorials/)

<p align="center"><a href="https://flashnas.tech/pl/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <strong>Polski</strong> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## Pobieranie i weryfikacja

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

W GitHub Releases wybierz plik odpowiedni dla używanego systemu operacyjnego i architektury procesora. Po pobraniu porównaj sumę kontrolną SHA-256 pliku z wartością podaną w manifeście tego samego wydania. Jeśli wartości się różnią, nie instaluj pliku.

| Platforma | Pliki instalacyjne · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

W poniższych poleceniach zastąp `FILE` nazwą pobranego pliku.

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
<summary>Poprzednie wydania · 2026-12-28</summary>

### Poprzednie wydania · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Kod źródłowy i licencja aplikacji mobilnej

Kod źródłowy aplikacji mobilnej jest udostępniany na licencji AGPL-3.0-only. Oprogramowanie hosta podlega odrębnej licencji.

Oficjalne pakiety instalacyjne aplikacji mobilnych i kompilacje lokalne korzystają z tego samego kompletnego kodu źródłowego klienta. Aby zbudować konkretne wydanie, przełącz się na odpowiadający mu tag i postępuj zgodnie z dołączonymi instrukcjami.

**Podpisywanie aplikacji** Repozytorium nie zawiera kluczy ani certyfikatów używanych do podpisywania oficjalnych wydań. Przed instalacją podpisz aplikację własnym kluczem. W systemie Android aktualizacja istniejącej instalacji wymaga zgodnego podpisu. Instalacja na fizycznym urządzeniu z systemem iOS wymaga również odpowiedniego profilu aprowizacji.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
