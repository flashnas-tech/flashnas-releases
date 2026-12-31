# FlashNAS Releases

FlashNAS gör din hemdator till en NAS. På din iPhone eller Android-telefon kan du hantera filer, bläddra bland album, spela upp musik och videor och säkerhetskopiera bilder och videor. Du kan även hantera nätverksdelningar, synkronisering och kameror. Filerna sparas i den mapp du väljer på datorn.

**[Senaste version](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Officiell webbplats](https://flashnas.tech/sv/) · [Videoguider](https://flashnas.tech/sv/tutorials/)

<p align="center"><a href="https://flashnas.tech/sv/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <strong>Svenska</strong> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## Hämta och installera · v5.0.7

| Enhet | Installationsfil | Extra hämtning | Totalt | Uppackat |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Endast för Mac med Apple-chip. Ingen version för Intel-baserade Mac-datorer. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 rekommenderas<br>Kompatibilitet med Windows 10 är inte bekräftad | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 installationsskript · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(rekommenderas)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Publicering i App Store pågår.** | — | — | — |

Uppackad storlek avser bara programfilerna. Faktisk diskanvändning varierar.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Öppna skivavbilden och dra FlashNAS till Program. Appen är signerad och notariserad av Apple.
- **Windows** — Kontrollera SHA-256 innan du kör det osignerade installationsprogrammet.
- **Android** — Öppna APK-filen och tryck på Installera.

När servern är klar skannar du QR-koden för anslutning, inte för nedladdning, med appen i samma hemnätverk. Skapa det första administratörskontot. Sök efter uppdateringar under Programuppdateringar på servern eller i Android-appen.

### Har Edge blockerat nedladdningen eller visar Windows en varning?

![Har Edge blockerat nedladdningen eller visar Windows en varning?](../windows-install-5.0.7.png)

1. Installationsprogrammet är osignerat. Tryck på Ctrl+J i Edge och läs varningen för filen. Välj Fler alternativ → Behåll → Visa mer → Behåll ändå endast om varningen gäller en ovanlig nedladdning och filen kommer från den här utgåvan. Låt SmartScreen vara aktiverat.
2. Öppna PowerShell i nedladdningsmappen och kör den här kontrollen. Avbryt om resultatet inte är `True`, om ett hot rapporteras eller om administratören blockerar filen.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Om den kontrollerade filen bara ger en varning om okänd utgivare väljer du Mer information → Kör ändå, om alternativet finns.

[Ladda ned installationsprogrammet för Windows igen](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### Ingen kamerabild i Windows?

Starta uppspelningen. Högerklicka på `go2rtc.exe` i Aktivitetshanteraren → Information och välj Öppna filsökväg. Gå till Windows-säkerhet → Brandvägg och nätverksskydd → Tillåt en app i brandväggen → Ändra inställningar och välj exakt den filen (Tillåt en annan app om den saknas). Markera endast Privat och bara om du använder ett betrott hemnätverk. Försök igen på samma Wi-Fi-nätverk.

### Debian 13 (Trixie) · ARM64

**Före installationen** — Starta med systemd. Om grundverktyg saknas kör du kommandona som root (`su -`) eller lägger till `sudo` före varje kommando. Hoppa annars över steget.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Automatisk installation eller reparation vid behov (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

Om APT misslyckas läser du den angivna loggen, åtgärdar paketproblemet och kör samma skriptkommando igen. `/var/log/flashnas-apt-*.log`

**Online · endast skriptet · rekommenderas**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Lokalt · båda filerna i samma mapp**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

Skriptet hämtar installationsfilen vid behov och verifierar den. I båda fallen installerar skriptet saknade medieverktyg som FFmpeg via APT. Om du kör `.run` direkt avbryts installationen om något verktyg saknas. Vid nyinstallation körs servern som root.

### Medieverktyg och tredjepartslicenser

| Komponent | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Videobearbetning · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Fotometadata · ExifTool | 8.98 MB | 10.90 MB | APT |
| Bildkonvertering | sips | ImageMagick · 12.29 MB | APT |
| Tredjepartslicenser | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac och Windows hämtar licenstexterna vid installationen. I Debian ingår de i installationsfilen. FlashNAS uppdaterar dem vid behov på alla tre systemen.

### Hämtas vid behov

| Funktion | Komponent | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Filsynkronisering | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Direktbild och inspelning från kameror | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Utföra nedladdningar på distans | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Fjärråtkomst / direkt P2P | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Fjärråtkomst | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Fjärråtkomst | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Fjärråtkomst | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Prova ZeroNews i Fastlandskina och ngrok i andra regioner för sporadisk åtkomst. Prova först en direktanslutning med Tailcat för stora filer.

Konfigurera Cloudflare Tunnel och domänen själv och lägg till HTTPS-adressen som en anpassad adress. Appen saknar inställningar för Cloudflare.

Delade komponenter hämtas en gång.

## Funktioner

✓ Stöds · △ Villkor gäller

| Funktioner på NAS-servern | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS-server | ✓ | ✓ | ✓ |
| Ta emot säkerhetskopior av foton och videor | ✓ | ✓ | ✓ |
| Lagra album och filer | ✓ | ✓ | ✓ |
| Indexera för fulltextsökning | ✓ | ✓ | ✓ |
| Filsynkronisering | ✓ | ✓ | ✓ |
| Flera användare och familjedelning | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Utföra nedladdningar på distans | ✓ | ✓ | ✓ |
| Direktbild och inspelning från kameror | ✓ | ✓ | ✓ |
| Fjärråtkomst / direkt P2P | △ | △ | △ |

| Funktioner i appen | Android | iOS |
| --- | :---: | :---: |
| Automatisk säkerhetskopiering av foton och videor | ✓ | △ |
| Hantera album | ✓ | ✓ |
| Uppspelningshastighet och videokompatibilitet | ✓ | ✓ |
| Hantera filer | ✓ | ✓ |
| Fulltextsökning | ✓ | ✓ |
| Bläddra offline | ✓ | ✓ |
| Filsynkronisering | ✓ | △ |
| Flera användare och familjedelning | ✓ | ✓ |
| Växla mellan NAS-enheter och konton | ✓ | ✓ |
| Starta nedladdningar på NAS-enheten | ✓ | ✓ |
| Se livevideo och spela upp inspelningar | ✓ | ✓ |
| Fjärråtkomst / direkt P2P | △ | △ |

**Foton och videor som går att spela upp direkt** Spela upp Motion Photos från Android på iPhone och Live Photos från iPhone på Android. Välj hastighet själv. FlashNAS anpassar videon till din enhet för jämnare uppspelning. Gör om den öppna mappen till ett album med ett tryck.

**△ Säkerhetskopiering och synk på iPhone** iOS avgör när säkerhetskopiering körs i bakgrunden. Filsynkronisering pausas i bakgrunden och fortsätter när du öppnar appen igen. Ge läs- och skrivbehörighet till de valda mapparna på båda plattformarna.

**△ Fildelning i Windows** Om fildelningen i Windows använder port 445 är SMB i FlashNAS inte tillgängligt. WebDAV fungerar fortfarande.

**△ P2P** Appen provar först det lokala nätverket och sedan Tailcat om det är aktiverat. Tailcat försöker först ansluta direkt via P2P och kan vidarebefordra krypterad trafik via en offentlig DERP-server. Vid behov växlar appen automatiskt till andra anslutningar du har ställt in. Håll NAS-enheten online. När en administratör har aktiverat P2P loggar du in en gång via hemmets wifi eller importerar en fullständig anslutningskod från en betrodd källa. För direkt IPv6 måste nätverken kunna nå varandra.

<details>
<summary>Komponent · Källa · Licens</summary>

| Komponent | Källa | Licens |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 korrigeringar](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Officiell nedladdning · zeronews.cc](https://zeronews.cc/download) | [Kommersiell · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Officiell nedladdning · bin.ngrok.com](https://ngrok.com/download) | [Kommersiell · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

I Windows använder FlashNAS FFmpeg och FFprobe från Gyan utan ändringar. Filen `vcomp140.dll` som FlashNAS lägger till för ImageMagick är identisk byte för byte med filen i Microsofts körmiljö för x64.

</details>

<a name="development"></a>
<a name="license"></a>

## Mobilappens källkod och licens

Mobilappens källkod omfattas av licensen [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). Värdprogramvaran har en separat licens.

[Tredjepartsprogram och licenser](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
