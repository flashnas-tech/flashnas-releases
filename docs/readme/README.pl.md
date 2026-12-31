# FlashNAS Releases

FlashNAS zamienia domowy komputer w serwer NAS. Na iPhonie lub telefonie z Androidem możesz zarządzać plikami, przeglądać albumy, odtwarzać muzykę i filmy, tworzyć kopie zapasowe zdjęć i filmów oraz zarządzać udziałami sieciowymi, synchronizacją i kamerami. Pliki trafiają do wybranego folderu na komputerze.

**[Najnowsza wersja](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Oficjalna strona](https://flashnas.tech/pl/) · [Poradniki wideo](https://flashnas.tech/pl/tutorials/)

<p align="center"><a href="https://flashnas.tech/pl/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <strong>Polski</strong> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## Pobieranie i instalacja · v5.0.7

| Urządzenie | Instalator | Dodatkowo | Łącznie | Po rozpakowaniu |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Tylko komputery Mac z układem Apple. Brak wersji dla komputerów Mac z procesorem Intel. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Zalecany system Windows 11<br>Zgodność z Windows 10 niepotwierdzona | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 skrypt instalacyjny · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(zalecane)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Trwa proces publikacji w App Store.** | — | — | — |

Rozmiar po rozpakowaniu obejmuje tylko pliki programu. Faktyczne użycie dysku może się różnić.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Otwórz obraz dysku i przeciągnij FlashNAS do folderu Aplikacje. Aplikacja jest podpisana i poświadczona przez Apple.
- **Windows** — Sprawdź SHA-256 przed uruchomieniem niepodpisanego instalatora.
- **Android** — Otwórz APK i stuknij Zainstaluj.

Po uruchomieniu serwera w tej samej sieci domowej zeskanuj w aplikacji kod QR połączenia, a nie pobierania. Utwórz pierwsze konto administratora. Sprawdź aktualizacje w sekcji aktualizacji oprogramowania serwera lub w aplikacji na Androida.

### Edge zablokował pobieranie lub Windows wyświetlił ostrzeżenie?

![Edge zablokował pobieranie lub Windows wyświetlił ostrzeżenie?](../windows-install-5.0.7.png)

1. Ten instalator nie ma podpisu cyfrowego. W Edge naciśnij Ctrl+J i przeczytaj ostrzeżenie dotyczące pliku. Tylko jeśli plik pochodzi z tego wydania, a ostrzeżenie dotyczy wyłącznie rzadkiego pobierania, wybierz Więcej opcji → Zachowaj → Pokaż więcej → Zachowaj mimo to. Pozostaw filtr SmartScreen włączony.
2. Otwórz PowerShell w folderze pobierania i uruchom tę weryfikację. Przerwij, jeśli wynik jest inny niż `True`, zgłoszono zagrożenie lub administrator blokuje plik.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Jeśli po weryfikacji pliku pojawi się tylko ostrzeżenie o nieznanym wydawcy, wybierz Więcej informacji → Uruchom mimo to, o ile ta opcja jest dostępna.

[Pobierz ponownie instalator dla systemu Windows](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### Brak obrazu z kamery w systemie Windows?

Rozpocznij odtwarzanie. W Menedżerze zadań na karcie Szczegóły kliknij prawym przyciskiem myszy `go2rtc.exe` i wybierz Otwórz lokalizację pliku. W aplikacji Zabezpieczenia Windows wybierz Zapora i ochrona sieci → Zezwalaj aplikacji na dostęp przez zaporę → Zmień ustawienia. Wybierz dokładnie ten plik. Jeśli go nie ma, kliknij Zezwalaj na dostęp innej aplikacji. W zaufanej sieci domowej zezwól na dostęp wyłącznie w sieciach prywatnych. Spróbuj ponownie w tej samej sieci Wi-Fi.

### Debian 13 (Trixie) · ARM64

**Przed instalacją** — Uruchom system z systemd. Jeśli brakuje podstawowych narzędzi, wykonaj polecenia jako root (`su -`) lub dodaj `sudo` przed każdym z nich. W przeciwnym razie pomiń ten krok.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Automatyczna instalacja lub naprawa w razie potrzeby (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

Jeśli APT zgłosi błąd, sprawdź wskazany dziennik, rozwiąż problem z pakietami i powtórz polecenie skryptu. `/var/log/flashnas-apt-*.log`

**Online · tylko skrypt · zalecane**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Lokalnie · oba pliki w jednym folderze**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

Skrypt w razie potrzeby pobiera instalator i sprawdza go. W obu przypadkach skrypt instaluje przez APT brakujące narzędzia multimedialne, takie jak FFmpeg. Sam plik `.run` przerywa instalację, jeśli brakuje narzędzia. Po nowej instalacji serwer działa jako root.

### Narzędzia multimedialne i licencje innych firm

| Składnik | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Przetwarzanie wideo · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Metadane zdjęć · ExifTool | 8.98 MB | 10.90 MB | APT |
| Konwersja obrazów | sips | ImageMagick · 12.29 MB | APT |
| Licencje innych firm | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac i Windows pobierają licencje podczas instalacji. Instalator Debiana już je zawiera. FlashNAS aktualizuje je w razie potrzeby na wszystkich trzech systemach.

### Pobieranie na żądanie

| Funkcja | Składnik | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Synchronizacja plików | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Obraz na żywo i nagrywanie z kamer | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Realizacja zdalnego pobierania | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Dostęp zdalny / bezpośrednie P2P | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Dostęp zdalny | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Dostęp zdalny | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Dostęp zdalny | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Do sporadycznego dostępu w Chinach kontynentalnych wybierz ZeroNews, a w innych regionach ngrok. Przy dużych plikach najpierw wypróbuj bezpośrednie połączenie Tailcat.

Skonfiguruj samodzielnie Cloudflare Tunnel i domenę, a następnie dodaj adres HTTPS jako adres niestandardowy. Aplikacja nie ma ekranu konfiguracji Cloudflare.

Wspólne składniki pobierane są raz.

## Funkcje

✓ Obsługiwane · △ Pod pewnymi warunkami

| Funkcje serwera NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Serwer NAS | ✓ | ✓ | ✓ |
| Odbieranie kopii zdjęć i filmów | ✓ | ✓ | ✓ |
| Przechowywanie albumów i plików | ✓ | ✓ | ✓ |
| Indeksowanie pełnotekstowe | ✓ | ✓ | ✓ |
| Synchronizacja plików | ✓ | ✓ | ✓ |
| Wielu użytkowników i udostępnianie rodzinie | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Realizacja zdalnego pobierania | ✓ | ✓ | ✓ |
| Obraz na żywo i nagrywanie z kamer | ✓ | ✓ | ✓ |
| Dostęp zdalny / bezpośrednie P2P | △ | △ | △ |

| Funkcje aplikacji | Android | iOS |
| --- | :---: | :---: |
| Automatyczna kopia zdjęć i filmów | ✓ | △ |
| Zarządzanie albumami | ✓ | ✓ |
| Prędkość odtwarzania i zgodność formatów wideo | ✓ | ✓ |
| Zarządzanie plikami | ✓ | ✓ |
| Wyszukiwanie pełnotekstowe | ✓ | ✓ |
| Przeglądanie offline | ✓ | ✓ |
| Synchronizacja plików | ✓ | △ |
| Wielu użytkowników i udostępnianie rodzinie | ✓ | ✓ |
| Przełączanie między serwerami NAS i kontami | ✓ | ✓ |
| Uruchamianie pobierania na NAS | ✓ | ✓ |
| Podgląd na żywo i odtwarzanie nagrań | ✓ | ✓ |
| Dostęp zdalny / bezpośrednie P2P | △ | △ |

**Zdjęcia i filmy gotowe do odtworzenia** Oglądaj Motion Photos z Androida na iPhonie i Live Photos z iPhone’a na Androidzie. Ustaw prędkość odtwarzania. FlashNAS dostosowuje sposób odtwarzania do urządzenia, aby filmy działały płynniej. Jednym dotknięciem zamień otwarty folder w album.

**△ Kopie i synchronizacja na iPhonie** System iOS decyduje, kiedy tworzyć kopie w tle. Synchronizacja plików zatrzymuje się w tle i jest wznawiana po otwarciu aplikacji. Na obu platformach zezwól na odczyt i zapis w synchronizowanych folderach.

**△ Udostępnianie plików w Windows** Jeśli udostępnianie plików w Windows zajmuje port 445, usługa SMB w FlashNAS jest niedostępna. WebDAV nadal działa.

**△ P2P** Aplikacja najpierw próbuje połączenia przez sieć lokalną, a następnie przez Tailcat, jeśli jest włączony. Tailcat preferuje bezpośrednie P2P i może przekazywać zaszyfrowane dane przez publiczny serwer DERP. W razie potrzeby aplikacja automatycznie przełącza się na inne skonfigurowane połączenia. NAS musi być online. Po włączeniu P2P przez administratora zaloguj się raz przez domowe Wi-Fi lub zaimportuj pełny kod połączenia z zaufanego źródła. Bezpośrednie połączenie IPv6 wymaga wzajemnej dostępności obu sieci.

<details>
<summary>Składnik · Źródło · Licencja</summary>

| Składnik | Źródło | Licencja |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 poprawek](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Oficjalne pobieranie · zeronews.cc](https://zeronews.cc/download) | [Komercyjne · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Oficjalne pobieranie · bin.ngrok.com](https://ngrok.com/download) | [Komercyjne · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

W systemie Windows FlashNAS używa niezmodyfikowanych wersji FFmpeg i FFprobe od Gyan. Plik `vcomp140.dll` dodany dla ImageMagick jest identyczny co do bajtu z plikiem w pakiecie środowiska uruchomieniowego Microsoft dla architektury x64.

</details>

<a name="development"></a>
<a name="license"></a>

## Kod źródłowy i licencja aplikacji mobilnej

Kod źródłowy aplikacji mobilnej jest udostępniany na licencji [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). Oprogramowanie hosta podlega odrębnej licencji.

[Oprogramowanie innych firm i licencje](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
