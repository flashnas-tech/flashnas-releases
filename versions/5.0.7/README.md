# FlashNAS 5.0.7

[Installers](https://github.com/flashnas-tech/flashnas-releases/releases/tag/v5.0.7) · [Debian setup](../../docs/debian-arm64.md) · [Components, licenses and sources](../../components/README.md)

## Plan your download

The installers start setup. A fresh desktop install also downloads required files from the FlashNAS download site. If you already have a matching component, setup can reuse it.

| Device | Installer | Additional setup downloads | Total transfer | Unpacked files |
| --- | ---: | ---: | ---: | ---: |
| Mac with Apple silicon | 32.38 MB | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 | 21.61 MB | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | 42 KB script + 31.07 MB installer | Hub · 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android ARM64 | 29.50 MB APK | — | **29.50 MB** | 71.28 MB |

FlashNAS Hub is required on all three server platforms. Setup downloads it automatically. On Debian, this happens during first setup even with a local installer.

Transfers count the installation files once, excluding metadata and retries. Unpacked sizes sum the matching 5.0.7 server and required component ZIP contents, or the APK contents on Android. They estimate program files only. Disk usage varies with the installer, system libraries, filesystem, caches and your data. On Debian allow more than 2 GiB free under `/var/lib` plus staging space under `/var/tmp`.

### What setup fetches

| Purpose | Mac | Windows | Debian |
| --- | ---: | ---: | --- |
| FlashNAS Hub | 18.99 MB | 19.04 MB | 22.89 MB |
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

Optional sizes are compressed downloads. Count shared dependencies only once. For example, camera recording on Debian adds about 13.80 MB for go2rtc and FlashNAS Camera Management. Hub is already installed. Third-party tunnels are separate and vary by provider.

## Verify the files

- [Windows and Debian SHA-256](SHA256SUMS)
- [Mac, Android and Android source SHA-256](SHA256SUMS-macOS-Android)
- [Android source archive](flashnas-mobile-5.0.7-source.zip) · [Matching Mobile commit](https://github.com/flashnas-tech/flashnas-mobile/tree/d694fdce5646498754b294b914d7104bd5b50dee) · [Build instructions](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.7/client/README.md)
- [Modified go2rtc source and patches](../../components/go2rtc/1.9.14.5/)

GitHub automatically generates two source archives from the release repository tag. Use the Mobile link above for the Android application source.
