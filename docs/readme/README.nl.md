# FlashNAS Releases

FlashNAS maakt van je computer thuis een NAS. Op je iPhone of Android-telefoon kun je bestanden beheren, albums bekijken, muziek en video's afspelen en back-ups maken van foto's en video's. Ook kun je netwerkshares, synchronisatie en camera's beheren. Je bestanden staan in een map naar keuze op je computer.

**[Nieuwste versie](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Officiële website](https://flashnas.tech/nl/) · [Video-instructies](https://flashnas.tech/nl/tutorials/)

<p align="center"><a href="https://flashnas.tech/nl/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <strong>Nederlands</strong> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## Downloaden en installeren · v5.0.7

| Apparaat | Installatiebestand | Extra download | Totaal | Uitgepakt |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Alleen voor Macs met Apple silicon. Geen versie voor Intel-Macs. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 aanbevolen<br>Compatibiliteit met Windows 10 niet bevestigd | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 installatiescript · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(aanbevolen)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Publicatie in de App Store is in behandeling.** | — | — | — |

De uitgepakte grootte omvat alleen programmabestanden. Het werkelijke schijfgebruik varieert.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Open de schijfkopie en sleep FlashNAS naar Apps. De app is ondertekend en door Apple genotariseerd.
- **Windows** — Controleer SHA-256 voordat je het niet-ondertekende installatiebestand uitvoert.
- **Android** — Open de APK en tik op Installeren.

Scan zodra de server klaar is via de app op hetzelfde thuisnetwerk de QR-code voor verbinding, niet die voor downloaden. Maak het eerste beheerdersaccount aan. Controleer op updates via Software-updates op de server of in de Android-app.

### Heeft Edge de download geblokkeerd of toont Windows een waarschuwing?

![Heeft Edge de download geblokkeerd of toont Windows een waarschuwing?](../windows-install-5.0.7.png)

1. Dit installatieprogramma is niet ondertekend. Druk in Edge op Ctrl+J en lees de waarschuwing voor dit bestand. Kies alleen als de waarschuwing een ongebruikelijke download betreft en het bestand uit deze release komt Meer opties → Behouden → Meer weergeven → Toch behouden. Laat SmartScreen ingeschakeld.
2. Open PowerShell in de downloadmap en voer deze controle uit. Stop als het resultaat afwijkt van `True`, er een bedreiging wordt gemeld of je beheerder het bestand blokkeert.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Als het gecontroleerde bestand alleen een waarschuwing over een onbekende uitgever geeft, kies dan Meer informatie → Toch uitvoeren, indien beschikbaar.

[Het Windows-installatieprogramma opnieuw downloaden](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### Geen camerabeeld in Windows?

Start het afspelen. Klik in Taakbeheer → Details met de rechtermuisknop op `go2rtc.exe` → Bestandslocatie openen. Selecteer precies dat bestand in Windows-beveiliging → Firewall- en netwerkbeveiliging → Een app toestaan door de firewall → Instellingen wijzigen (kies Een andere app toestaan als het bestand ontbreekt). Vink alleen Particulier aan en doe dat alleen op een vertrouwd thuisnetwerk. Probeer het opnieuw op hetzelfde wifi-netwerk.

### Debian 13 (Trixie) · ARM64

**Voor de installatie** — Start op met systemd. Ontbreken er basisprogramma’s? Voer deze opdrachten uit als root (`su -`) of zet voor elke opdracht `sudo`. Sla deze stap anders over.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Automatische installatie of reparatie indien nodig (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

Controleer bij een APT-fout het aangegeven logboek, los het pakketprobleem op en herhaal de scriptopdracht. `/var/log/flashnas-apt-*.log`

**Online · alleen het script · aanbevolen**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Lokaal · beide bestanden in dezelfde map**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

Het script downloadt het pakket indien nodig en controleert het. Bij beide methoden installeert het script ontbrekende mediaprogramma’s zoals FFmpeg via APT. Als u alleen het `.run`-bestand start, stopt de installatie als er een programma ontbreekt. Na een nieuwe installatie draait de server als root.

### Mediatools en licenties van derden

| Onderdeel | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Videoverwerking · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Fotometadata · ExifTool | 8.98 MB | 10.90 MB | APT |
| Beeldconversie | sips | ImageMagick · 12.29 MB | APT |
| Licenties van derden | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac en Windows downloaden de licentieteksten tijdens de installatie. Debian levert ze mee. FlashNAS werkt ze zo nodig op alle drie de systemen bij.

### Downloads op aanvraag

| Functie | Onderdeel | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Bestanden synchroniseren | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Live camerabeelden en opnames | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Downloads op afstand uitvoeren | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Toegang op afstand / directe P2P-verbinding | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Toegang op afstand | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Toegang op afstand | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Toegang op afstand | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Probeer voor incidentele toegang ZeroNews op het Chinese vasteland en ngrok elders. Probeer voor grote bestanden eerst een directe Tailcat-verbinding.

Stel Cloudflare Tunnel en het domein zelf in en voeg de HTTPS-URL toe als aangepast adres. De app heeft geen Cloudflare-instellingen.

Gedeelde onderdelen worden één keer gedownload.

## Functies

✓ Ondersteund · △ Onder voorwaarden

| Functies van de NAS-server | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS-server | ✓ | ✓ | ✓ |
| Back-ups van foto’s en video’s ontvangen | ✓ | ✓ | ✓ |
| Albums en bestanden opslaan | ✓ | ✓ | ✓ |
| Volledige tekst indexeren | ✓ | ✓ | ✓ |
| Bestanden synchroniseren | ✓ | ✓ | ✓ |
| Meerdere gebruikers en delen met je gezin | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Downloads op afstand uitvoeren | ✓ | ✓ | ✓ |
| Live camerabeelden en opnames | ✓ | ✓ | ✓ |
| Toegang op afstand / directe P2P-verbinding | △ | △ | △ |

| Functies van de app | Android | iOS |
| --- | :---: | :---: |
| Automatische back-up van foto’s en video’s | ✓ | △ |
| Albums beheren | ✓ | ✓ |
| Afspeelsnelheid en videocompatibiliteit | ✓ | ✓ |
| Bestanden beheren | ✓ | ✓ |
| Volledige tekst doorzoeken | ✓ | ✓ |
| Offline bladeren | ✓ | ✓ |
| Bestanden synchroniseren | ✓ | △ |
| Meerdere gebruikers en delen met je gezin | ✓ | ✓ |
| Wisselen tussen NAS-apparaten en accounts | ✓ | ✓ |
| Downloads op de NAS starten | ✓ | ✓ |
| Live meekijken en opnames terugkijken | ✓ | ✓ |
| Toegang op afstand / directe P2P-verbinding | △ | △ |

**Foto’s en video’s meteen afspelen** Speel Android Motion Photos af op je iPhone en iPhone Live Photos op Android. Kies zelf de snelheid. FlashNAS past de weergave aan je apparaat aan om video’s vloeiender af te spelen. Maak met één tik een album van de geopende map.

**△ Back-ups en synchronisatie op iPhone** iOS bepaalt wanneer back-ups op de achtergrond worden gemaakt. Bestandssynchronisatie pauzeert op de achtergrond en gaat verder zodra je de app weer opent. Geef op beide platforms lees- en schrijftoegang tot de mappen die je synchroniseert.

**△ Windows-bestandsdeling** Als Windows poort 445 gebruikt om bestanden te delen, is SMB van FlashNAS niet beschikbaar. WebDAV blijft werken.

**△ P2P** De app probeert eerst je lokale netwerk en daarna Tailcat als je dat hebt ingeschakeld. Tailcat geeft voorrang aan een directe P2P-verbinding en kan versleuteld verkeer doorsturen via een openbare DERP-server. Zo nodig schakelt de app automatisch over op andere ingestelde routes. Houd de NAS online. Zodra een beheerder P2P inschakelt, meld je je één keer aan via je wifi thuis of importeer je een volledige verbindingscode van een vertrouwde bron. Voor direct IPv6 moeten de netwerken elkaar kunnen bereiken.

<details>
<summary>Onderdeel · Herkomst · Licentie</summary>

| Onderdeel | Herkomst | Licentie |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 patches](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Officiële download · zeronews.cc](https://zeronews.cc/download) | [Commercieel · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Officiële download · bin.ngrok.com](https://ngrok.com/download) | [Commercieel · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

Op Windows gebruikt FlashNAS de ongewijzigde versies van FFmpeg en FFprobe van Gyan. Het bestand `vcomp140.dll` dat FlashNAS voor ImageMagick toevoegt, is byte voor byte gelijk aan het bestand in de x64-runtime van Microsoft.

</details>

<a name="development"></a>
<a name="license"></a>

## Broncode en licentie van de mobiele app

De broncode van de mobiele app valt onder [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). Voor de hostsoftware geldt een aparte licentie.

[Software van derden en licenties](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
