# FlashNAS Releases

FlashNAS macht deinen Computer zu Hause zum NAS. Auf deinem iPhone oder Android-Smartphone kannst du Dateien verwalten, Alben durchsehen, Musik und Videos abspielen, Fotos und Videos sichern sowie Netzwerkfreigaben, Synchronisierung und Kameras verwalten. Deine Dateien liegen in einem Ordner deiner Wahl auf dem Computer.

**[Neueste Version](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Offizielle Website](https://flashnas.tech/de/) · [Videoanleitungen](https://flashnas.tech/de/tutorials/)

<p align="center"><a href="https://flashnas.tech/de/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <strong>Deutsch</strong> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## Download und Installation · v5.0.7

| Gerät | Installationsdatei | Zusätzlich | Gesamt | Entpackt |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Nur für Macs mit Apple-Chip. Keine Version für Intel-Macs. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 empfohlen<br>Windows 10 nicht bestätigt | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 Installationsskript · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(empfohlen)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Veröffentlichung im App Store läuft.** | — | — | — |

Die entpackte Größe umfasst nur Programmdateien. Der tatsächliche Platzbedarf variiert.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Das Image öffnen und FlashNAS in Programme ziehen. Die App ist signiert und von Apple notarisiert.
- **Windows** — Vor dem Start des unsignierten Installers SHA-256 prüfen.
- **Android** — APK öffnen und auf Installieren tippen.

Sobald der Server läuft, im selben Heimnetz mit der App den Verbindungs-QR-Code statt des Downloadcodes scannen und das erste Administratorkonto erstellen. Updates am Server unter „Softwareupdates“ oder in der Android-App prüfen.

### Hat Edge den Download blockiert oder zeigt Windows eine Warnung an?

![Hat Edge den Download blockiert oder zeigt Windows eine Warnung an?](../windows-install-5.0.7.png)

1. Dieses Installationsprogramm ist nicht signiert. Drücke in Edge Strg+J und prüfe die Warnung für diese Datei. Wähle nur bei einer Warnung wegen eines ungewöhnlichen Downloads aus dieser Veröffentlichung Weitere Optionen → Beibehalten → Mehr anzeigen → Trotzdem beibehalten. Lass SmartScreen aktiviert.
2. Öffne PowerShell im Downloadordner und führe diese Prüfung aus. Brich ab, wenn das Ergebnis nicht `True` ist, eine Bedrohung gemeldet wird oder dein Administrator die Datei blockiert.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Wenn bei der geprüften Datei nur eine Warnung wegen eines unbekannten Herausgebers erscheint, wähle Weitere Informationen → Trotzdem ausführen, sofern verfügbar.

[Windows-Installationsprogramm erneut herunterladen](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### Kein Kamerabild unter Windows?

Starte die Wiedergabe. Klicke im Task-Manager unter Details mit der rechten Maustaste auf `go2rtc.exe` → Dateipfad öffnen. Wähle unter Windows-Sicherheit → Firewall- & Netzwerkschutz → Zugriff von App durch Firewall zulassen → Einstellungen ändern genau diese Datei aus (falls sie fehlt: Andere App zulassen). Erlaube nur Privat und nur in einem vertrauenswürdigen Heimnetzwerk. Versuche es im selben WLAN erneut.

### Debian 13 (Trixie) · ARM64

**Vor der Installation** — Mit systemd starten. Fehlende Basiswerkzeuge als root (`su -`) oder mit `sudo` vor jedem Befehl installieren. Bei vollständiger Ausstattung überspringen.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Automatische Installation oder Reparatur bei Bedarf (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

Bei APT-Fehlern das angezeigte Protokoll prüfen, das Paketproblem beheben und den Skriptbefehl wiederholen. `/var/log/flashnas-apt-*.log`

**Online · nur das Skript · empfohlen**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Lokal · beide Dateien im selben Ordner**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

Das Skript lädt das Paket bei Bedarf und prüft es. In beiden Fällen installiert das Skript fehlende Medienwerkzeuge wie FFmpeg über APT. Beim direkten Start der `.run`-Datei bricht die Installation ab, wenn ein Werkzeug fehlt. Bei Neuinstallation läuft der Server als root.

### Medienwerkzeuge und Lizenzhinweise Dritter

| Komponente | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Videoverarbeitung · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Fotometadaten · ExifTool | 8.98 MB | 10.90 MB | APT |
| Bildkonvertierung | sips | ImageMagick · 12.29 MB | APT |
| Lizenzhinweise Dritter | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac und Windows laden die Hinweise bei der Einrichtung. Bei Debian liegen sie im Installer. FlashNAS aktualisiert sie bei Bedarf auf allen drei Systemen.

### Downloads bei Bedarf

| Funktion | Komponente | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Dateien synchronisieren | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Livebild und Kameraaufzeichnung | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Downloads auf dem NAS ausführen | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Fernzugriff / direkte P2P-Verbindung | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Fernzugriff | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Fernzugriff | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Fernzugriff | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Für gelegentlichen Zugriff empfehlen wir in Festlandchina ZeroNews, andernorts ngrok. Für große Dateien zuerst eine direkte Tailcat-Verbindung versuchen.

Cloudflare Tunnel und Domain selbst einrichten und die HTTPS-URL als eigene Adresse in der App hinzufügen. Die App hat keine Cloudflare-Einrichtung.

Gemeinsame Komponenten werden nur einmal geladen.

## Funktionen

✓ Unterstützt · △ Unter bestimmten Bedingungen

| Funktionen des NAS-Servers | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS-Server | ✓ | ✓ | ✓ |
| Foto- und Videosicherungen empfangen | ✓ | ✓ | ✓ |
| Alben und Dateien speichern | ✓ | ✓ | ✓ |
| Volltextindex erstellen | ✓ | ✓ | ✓ |
| Dateien synchronisieren | ✓ | ✓ | ✓ |
| Mehrere Nutzer und Familienfreigaben | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Downloads auf dem NAS ausführen | ✓ | ✓ | ✓ |
| Livebild und Kameraaufzeichnung | ✓ | ✓ | ✓ |
| Fernzugriff / direkte P2P-Verbindung | △ | △ | △ |

| Funktionen der App | Android | iOS |
| --- | :---: | :---: |
| Automatische Foto- und Videosicherung | ✓ | △ |
| Alben verwalten | ✓ | ✓ |
| Wiedergabegeschwindigkeit und Videoformatanpassung | ✓ | ✓ |
| Dateien verwalten | ✓ | ✓ |
| Volltextsuche | ✓ | ✓ |
| Offline stöbern | ✓ | ✓ |
| Dateien synchronisieren | ✓ | △ |
| Mehrere Nutzer und Familienfreigaben | ✓ | ✓ |
| Zwischen NAS-Geräten und Konten wechseln | ✓ | ✓ |
| Downloads auf dem NAS starten | ✓ | ✓ |
| Livebild und Aufnahmen ansehen | ✓ | ✓ |
| Fernzugriff / direkte P2P-Verbindung | △ | △ |

**Fotos und Videos direkt abspielen** Spiele Android Motion Photos auf dem iPhone und iPhone Live Photos auf Android ab. Du bestimmst das Tempo. FlashNAS passt die Videowiedergabe an dein Gerät an, damit sie flüssiger läuft. Ein Tipp macht den geöffneten Ordner zum Album.

**△ Sicherung und Synchronisierung auf dem iPhone** iOS legt fest, wann Sicherungen im Hintergrund laufen. Die Dateisynchronisierung pausiert im Hintergrund und läuft weiter, sobald du die App wieder öffnest. Beide Plattformen benötigen Lese- und Schreibzugriff auf die ausgewählten Ordner.

**△ Windows-Dateifreigabe** Belegt die Windows-Dateifreigabe Port 445, ist SMB in FlashNAS nicht verfügbar. WebDAV funktioniert weiterhin.

**△ P2P** Die App versucht es zuerst im lokalen Netz, dann über Tailcat, sofern aktiviert. Tailcat bevorzugt eine direkte P2P-Verbindung und kann verschlüsselte Daten über einen öffentlichen DERP-Server leiten. Bei Bedarf wechselt die App automatisch zu anderen eingerichteten Verbindungen. Das NAS muss online bleiben. Sobald ein Administrator P2P aktiviert hat, melde dich einmal im heimischen WLAN an oder importiere einen vollständigen Verbindungscode aus vertrauenswürdiger Quelle. Für direktes IPv6 müssen beide Netze einander erreichen.

<details>
<summary>Komponente · Herkunft · Lizenz</summary>

| Komponente | Herkunft | Lizenz |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 Patches](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Offizieller Download · zeronews.cc](https://zeronews.cc/download) | [Kommerziell · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Offizieller Download · bin.ngrok.com](https://ngrok.com/download) | [Kommerziell · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

Unter Windows verwendet FlashNAS FFmpeg und FFprobe unverändert von Gyan. Die für ImageMagick hinzugefügte Datei `vcomp140.dll` stimmt Byte für Byte mit der Datei aus dem x64-Laufzeitpaket von Microsoft überein.

</details>

<a name="development"></a>
<a name="license"></a>

## Quellcode und Lizenz der mobilen App

Der Quellcode der mobilen App steht unter [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). Für die Hostsoftware gilt eine separate Lizenz.

[Drittsoftware und Lizenzen](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
