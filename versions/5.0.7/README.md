# FlashNAS v5.0.7

[Installers](https://github.com/flashnas-tech/flashnas-releases/releases/tag/v5.0.7) · [Debian setup](../../docs/debian-arm64.md) · [Components, licenses and sources](../../components/README.md)

## Plan your download

| Device | Installer | Additional setup downloads | Total transfer | Unpacked files |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+ · Apple silicon only, no Intel Mac build | 32.38 MB | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 recommended<br>Windows 10 compatibility unconfirmed | 21.61 MB | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | 42 KB script + 31.07 MB installer | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | 29.50 MB APK | — | **29.50 MB** | 71.28 MB |
| iPhone | App Store release in progress | — | — | — |

Transfers count the installation files once, excluding metadata and retries. Unpacked sizes sum the matching 5.0.7 server and required component ZIP contents, or the APK contents on Android. They estimate program files only. Disk usage varies with the installer, system libraries, filesystem, caches and your data. On Debian allow more than 2 GiB free under `/var/lib` plus staging space under `/var/tmp`.

### Install, pair and update

[SHA-256 · Windows / macOS / Debian / Android](SHA256SUMS-all.txt)

- **macOS** — Open the disk image and drag FlashNAS to Applications. Apple has notarized the signed app.
- **Windows** — Check SHA-256 before running the unsigned installer.
- **Android** — Open the APK and tap Install.

Start the server and wait for it to be ready. On the same home network, use the app to scan the connection QR code, not the download code. Create the first administrator account. To update, open Software updates on the server or check for updates in the Android app.

### Edge blocked the download or Windows showed a warning?

![Edge blocked the download or Windows showed a warning?](../../docs/windows-install-5.0.7.png)

1. This installer is unsigned. In Edge, press Ctrl+J to review the warning. Only if Edge says this official file is uncommon, choose More options → Keep → Show more → Keep anyway. Leave SmartScreen on.
2. Open PowerShell in the download folder. Run this check. Stop if the result is not `True`, a threat is reported, or your administrator blocks the file.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

If SmartScreen only says the verified app is unrecognized, choose More info → Run anyway if available.

[Download the Windows installer again](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### No camera picture on Windows?

Start playback. In Task Manager → Details, right-click `go2rtc.exe` → Open file location. In Windows Security → Firewall & network protection → Allow an app through firewall → Change settings, select that exact file (Allow another app if missing). Allow Private only on a trusted home network. Retry on the same Wi-Fi.

### Media tools and third-party notices

| Purpose | Mac | Windows | Debian |
| --- | ---: | ---: | --- |
| Video processing and inspection · FFmpeg and FFprobe | 20.29 MB | 62.41 MB | APT |
| Photo metadata · ExifTool | 8.98 MB | 10.90 MB | APT |
| Image conversion | System sips | ImageMagick 12.29 MB | APT |
| Third-party notices | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac and Windows download these notices during setup. Debian includes them in the installer. All three systems update them with FlashNAS when needed.

Windows ImageMagick includes the Microsoft OpenMP runtime. [Windows component details](../../components/README.md#windows-image-processing). Debian checks `ffmpeg`, `imagemagick`, `imagemagick-7.q16` and `libimage-exiftool-perl`. APT transfer sizes depend on existing packages and dependencies.

## Features and optional downloads

| Feature | What gets downloaded | Mac | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Photo backup, albums, file browsing, SMB and WebDAV | Included in base setup | — | — | — |
| Sync folders | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Live camera view and recording | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Start downloads on your server | Gopeed + remote downloader app | 39.81 MB | 40.39 MB | 38.80 MB |
| Peer-to-peer access | Tailcat | 7.06 MB | 7.67 MB | [7.08 MB from Tailscale](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) |
| Remote access | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Remote access | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Remote access | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

For occasional access, try ZeroNews in mainland China or ngrok elsewhere. For large transfers, try a direct Tailcat connection first.

Set up Cloudflare Tunnel and your domain yourself, then add the HTTPS URL as a custom address in the app. The app has no Cloudflare setup screen.

The table shows download sizes. Count shared dependencies only once. For example, camera recording on Debian adds about 13.80 MB for go2rtc and FlashNAS Camera Management.

| Component | Origin | License |
| --- | --- | --- |
| ZeroNews 4.1.6 | [Official download · zeronews.cc](https://zeronews.cc/download) | [Commercial · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Official download · bin.ngrok.com](https://ngrok.com/download) | [Commercial · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

## Verify the files

- [SHA-256 for all five downloads and the Android source archive](SHA256SUMS-all.txt)
- [Android source archive](flashnas-mobile-5.0.7-source.zip) · [Matching Mobile commit](https://github.com/flashnas-tech/flashnas-mobile/tree/d694fdce5646498754b294b914d7104bd5b50dee) · [Build instructions](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.7/client/README.md)
- [Modified go2rtc source and patches](../../components/go2rtc/1.9.14.5/)

GitHub automatically generates two source archives from the release repository tag. Use the Mobile link above for the Android application source.
