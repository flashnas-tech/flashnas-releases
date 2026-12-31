# FlashNAS Releases

FlashNAS 把家裡的電腦變成 NAS。你可以用 iPhone 或 Android 手機管理檔案、瀏覽相簿、播放影音、備份照片和影片，也能管理網路共享、同步和攝影機。檔案會存在你指定的電腦資料夾中。

**[最新版本](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [官方網站](https://flashnas.tech/zh-Hant/) · [教學影片](https://flashnas.tech/zh-Hant/tutorials/)

<p align="center"><a href="https://flashnas.tech/zh-Hant/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <strong>繁體中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## 下載與安裝 · v5.0.7

| 平台 | 安裝檔 | 安裝時另行下載 | 首次下載總量 | 解壓後大小 |
| --- | ---: | ---: | ---: | ---: |
| Mac · Apple silicon | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [SH · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) + [RUN · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |

解壓後大小僅計算程式檔案，實際磁碟用量依系統與資料而異。

**SHA-256** · [Windows / Debian](../../versions/5.0.7/SHA256SUMS) · [macOS / Android](../../versions/5.0.7/SHA256SUMS-macOS-Android)

- **macOS** — 開啟磁碟映像檔，將 FlashNAS 拖到「應用程式」。程式已簽署並通過 Apple 公證。
- **Windows** — 安裝程式未簽署，執行前請核對 SHA-256。
- **Android** — 開啟 APK 並點選「安裝」。

### Debian 13 (Trixie) · ARM64

**線上安裝，只下載指令碼**

```sh
sudo bash ./install-5.0.7-16.sh
```

**本機安裝，將兩個檔案放在同一資料夾**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

指令碼會下載並驗證安裝檔，指定本機檔案時不會重複下載。兩種方式都可能使用 APT。全新安裝的服務以 root 身分執行。

**APT** · `ffmpeg` · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

### 媒體工具與第三方授權文件

| 元件 | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| 影片處理 · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| 照片中繼資料 · ExifTool | 8.98 MB | 10.90 MB | APT |
| 圖片轉換 | sips | ImageMagick · 12.29 MB | APT |
| 第三方授權文件 | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac 和 Windows 首次安裝時會下載授權文件，Debian 安裝檔已包含文件。三個平台都會在更新 FlashNAS 時視需要補齊或更新。

### 按需下載

| 功能 | 元件 | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| 檔案同步 | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| 攝影機即時影像與錄影 | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| 執行遠端下載 | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| 遠端存取 / P2P 直連 | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| 遠端存取 | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| 遠端存取 | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| 遠端存取 | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

使用 Cloudflare Tunnel 時，請先在自己的 Cloudflare 帳戶中設定網域和通道，再將通道權杖填入 FlashNAS。

共用元件只下載一次。

## 功能說明

✓ 支援 · △ 有使用條件

| 主機功能 | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS 主機 | ✓ | ✓ | ✓ |
| 接收照片與影片備份 | ✓ | ✓ | ✓ |
| 相簿與檔案儲存 | ✓ | ✓ | ✓ |
| 全文搜尋索引 | ✓ | ✓ | ✓ |
| 檔案同步 | ✓ | ✓ | ✓ |
| 多位使用者與家庭共享 | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| 執行遠端下載 | ✓ | ✓ | ✓ |
| 攝影機即時影像與錄影 | ✓ | ✓ | ✓ |
| 遠端存取 / P2P 直連 | △ | △ | △ |

| App 功能 | Android | iOS |
| --- | :---: | :---: |
| 照片與影片自動備份 | ✓ | △ |
| 相簿管理 | ✓ | ✓ |
| 影片倍速與相容播放 | ✓ | ✓ |
| 檔案管理 | ✓ | ✓ |
| 全文搜尋 | ✓ | ✓ |
| 離線瀏覽 | ✓ | ✓ |
| 檔案同步 | ✓ | △ |
| 多位使用者與家庭共享 | ✓ | ✓ |
| 多台 NAS 與多個帳號切換 | ✓ | ✓ |
| 發起遠端下載 | ✓ | ✓ |
| 攝影機即時影像與回放 | ✓ | ✓ |
| 遠端存取 / P2P 直連 | △ | △ |

**照片和影片，打開就能看** Android 拍的動態相片（Motion Photos）能在 iPhone 播放，iPhone 拍的原況照片（Live Photos）也能在 Android 播放。看影片時可調整播放速度，FlashNAS 會針對裝置做相容性處理，讓播放更順暢。瀏覽資料夾時，輕點一下就能將目前的資料夾轉成相簿。

**△ iPhone 備份與同步** iOS 決定何時在背景自動備份。App 進入背景時會暫停檔案同步，回到前景後繼續。Android 和 iPhone 都需要所選同步資料夾的讀寫權限。

**△ Windows 檔案共用** 如果 Windows 的檔案共用已占用連接埠 445，就無法使用 FlashNAS 的 SMB。WebDAV 不受影響。

**△ P2P** App 先嘗試區域網路，再使用已啟用的 Tailcat。Tailcat 優先嘗試 P2P 直連，無法直連時可能透過公用 DERP 伺服器中繼加密流量。如果仍無法連線，App 會自動切換到你設定的其他路徑。請讓 NAS 保持連線。管理員啟用 P2P 後，用家中 Wi-Fi 登入一次，或匯入來源可信的完整連線碼。IPv6 直連需要兩端網路互通。

## 元件 · 來源 · 授權

| 元件 | 來源 | 授權 |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 個修補程式](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |

<a name="development"></a>
<a name="license"></a>

## 行動裝置端原始碼與授權

行動裝置端原始碼採用 [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) 授權，主機軟體另行授權。

[第三方軟體與授權](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
