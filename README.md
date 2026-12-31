# FlashNAS Releases

FlashNAS turns a computer at home into a NAS. Use your iPhone or Android phone to browse files and albums, stream music and video, and back up photos to a folder you choose. You can also manage network shares, sync folders and view cameras.

**[Latest release](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Official website](https://flashnas.tech/en/) · [Video tutorials](https://flashnas.tech/en/tutorials/)

<p align="center"><a href="https://flashnas.tech/en/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><strong>English</strong> · <a href="docs/readme/README.zh-Hans.md">简体中文</a> · <a href="docs/readme/README.zh-Hant.md">繁體中文</a> · <a href="docs/readme/README.ja.md">日本語</a> · <a href="docs/readme/README.ko.md">한국어</a> · <a href="docs/readme/README.de.md">Deutsch</a> · <a href="docs/readme/README.fr.md">Français</a> · <a href="docs/readme/README.es.md">Español</a> · <a href="docs/readme/README.it.md">Italiano</a> · <a href="docs/readme/README.pt-BR.md">Português (Brasil)</a> · <a href="docs/readme/README.nl.md">Nederlands</a> · <a href="docs/readme/README.pl.md">Polski</a> · <a href="docs/readme/README.sv.md">Svenska</a> · <a href="docs/readme/README.ru.md">Русский</a> · <a href="docs/readme/README.tr.md">Türkçe</a> · <a href="docs/readme/README.uk.md">Українська</a></p>

## Download and install · v5.0.7

| Device | Installer | Setup downloads | Total download | Unpacked |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Apple silicon only. No Intel Mac build. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 recommended<br>Windows 10 compatibility unconfirmed | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 installation script · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(recommended)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **App Store release in progress.** | — | — | — |

Unpacked package sizes estimate program files only. Actual disk use varies.

[SHA-256 · Windows / macOS / Debian / Android](versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Open the disk image and drag FlashNAS to Applications. Apple has notarized the signed app.
- **Windows** — Check SHA-256 before running the unsigned installer.
- **Android** — Open the APK and tap Install.

Start the server and wait for it to be ready. On the same home network, use the app to scan the connection QR code, not the download code. Create the first administrator account. To update, open Software updates on the server or check for updates in the Android app.

### Edge blocked the download or Windows showed a warning?

![Edge blocked the download or Windows showed a warning?](docs/windows-install-5.0.7.png)

1. This installer is unsigned. In Edge, press Ctrl+J to review the warning. Only if Edge says this official file is uncommon, choose More options → Keep → Show more → Keep anyway. Leave SmartScreen on.
2. Open PowerShell in the download folder. Run this check. Stop if the result is not `True`, a threat is reported, or your administrator blocks the file.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

If SmartScreen only says the verified app is unrecognized, choose More info → Run anyway if available.

[Download the Windows installer again](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### No camera picture on Windows?

Start playback. In Task Manager → Details, right-click `go2rtc.exe` → Open file location. In Windows Security → Firewall & network protection → Allow an app through firewall → Change settings, select that exact file (Allow another app if missing). Allow Private only on a trusted home network. Retry on the same Wi-Fi.

### Debian 13 (Trixie) · ARM64

**Before installation** — Boot with systemd. If base tools are missing, run these commands as root (`su -`). If you use sudo, prefix each command with `sudo`. Skip this step if the tools are installed.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Installed or repaired automatically as needed (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

If APT fails, check the log shown on screen, fix the package issue and rerun the same script command. `/var/log/flashnas-apt-*.log`

**Online · script only · recommended**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Local · both files in one folder**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

On Debian, the online script downloads and verifies the installer from `download.flashnas.tech`. Local setup verifies and uses the file you supplied. Both methods use the script to install missing media tools such as FFmpeg through APT. Running the `.run` file alone stops if a required tool is missing. Use an interactive terminal with sudo, systemd, Python 3 and a trusted private IPv4 LAN. Allow more than 2 GiB free under `/var/lib` and space for the installer under `/var/tmp`. Fresh installations run the server as root. Open the address printed by setup on port 39101 to finish.

### Media tools and third-party notices

| Component | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Video processing · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Photo metadata · ExifTool | 8.98 MB | 10.90 MB | APT |
| Image conversion | sips | ImageMagick · 12.29 MB | APT |
| Third-party notices | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac and Windows download these notices during setup. Debian includes them in the installer. All three systems update them with FlashNAS when needed.

### On-demand downloads

| Feature | Component | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| File sync | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Live camera feeds and recording | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Run remote downloads | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Remote access / Direct P2P | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Remote access | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Remote access | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Remote access | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

For occasional access, try ZeroNews in mainland China or ngrok elsewhere. For large transfers, try a direct Tailcat connection first.

Set up Cloudflare Tunnel and your domain yourself, then add the HTTPS URL as a custom address in the app. The app has no Cloudflare setup screen.

FlashNAS Camera Management controls cameras and schedules recordings. go2rtc handles the video streams. The table counts both downloads together. FlashNAS reuses matching components already installed.

## Features

✓ Supported · △ Conditions apply

| Host features | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS host | ✓ | ✓ | ✓ |
| Receive photo and video backups | ✓ | ✓ | ✓ |
| Album and file storage | ✓ | ✓ | ✓ |
| Full-text indexing | ✓ | ✓ | ✓ |
| File sync | ✓ | ✓ | ✓ |
| Multiple users and family sharing | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Run remote downloads | ✓ | ✓ | ✓ |
| Live camera feeds and recording | ✓ | ✓ | ✓ |
| Remote access / Direct P2P | △ | △ | △ |

| App features | Android | iOS |
| --- | :---: | :---: |
| Automatic photo and video backup | ✓ | △ |
| Album management | ✓ | ✓ |
| Video speed controls and format compatibility | ✓ | ✓ |
| File management | ✓ | ✓ |
| Full-text search | ✓ | ✓ |
| Offline browsing | ✓ | ✓ |
| File sync | ✓ | △ |
| Multiple users and family sharing | ✓ | ✓ |
| Multiple NAS devices and accounts | ✓ | ✓ |
| Start remote downloads | ✓ | ✓ |
| Live camera view and playback | ✓ | ✓ |
| Remote access / Direct P2P | △ | △ |

**Photos and videos that just play** Play Android Motion Photos on iPhone and iPhone Live Photos on Android. Choose the playback speed. FlashNAS adapts videos to your device for smoother playback. Turn the folder you’re viewing into an album with one tap.

**△ iPhone backup and sync** iOS schedules background backups. File sync pauses in the background and resumes when you reopen the app. On both platforms, allow read and write access to the folders you sync.

**△ Windows file sharing** If Windows file sharing uses port 445, FlashNAS SMB is unavailable. WebDAV still works.

**△ P2P** The app tries your local network first, then Tailcat if enabled. Tailcat tries direct P2P and may relay encrypted traffic through a public DERP server. If needed, the app automatically switches to other routes you’ve set up. Keep the NAS online. After an admin enables P2P, sign in once on home Wi-Fi or import a complete connection code from a trusted source. Direct IPv6 requires both networks to reach each other.

<details>
<summary>Component · Origin · License</summary>

| Component | Origin | License |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 patches](components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Official download · zeronews.cc](https://zeronews.cc/download) | [Commercial · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Official download · bin.ngrok.com](https://ngrok.com/download) | [Commercial · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

Windows uses Gyan’s unmodified FFmpeg and FFprobe binaries. The source archive includes FFmpeg and its configuration, but lacks some dependency sources and the complete build recipe. FlashNAS adds Microsoft’s `vcomp140.dll` to the original ImageMagick files. The DLL has separate Microsoft terms. Its original installer and redistribution grant remain unverified.

On Debian, Syncthing comes directly from the upstream binary release in a FlashNAS ZIP, outside APT. FlashNAS builds go2rtc from upstream 1.9.14 with six patches.

</details>

<a name="development"></a>
<a name="license"></a>

## Source code and licenses

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) is available under [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). FlashNAS Server is proprietary and licensed under the [FlashNAS terms](https://flashnas.tech/en/terms/).

[Third-party software and licenses](THIRD-PARTY.md) · [Android 5.0.7 · ZIP](versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](docs/debian-arm64.md)

[support@flashnas.tech](mailto:support@flashnas.tech)
