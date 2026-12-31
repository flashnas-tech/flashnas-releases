# FlashNAS Releases

FlashNAS 把家裡的電腦變成 NAS。你可以用 iPhone 或 Android 手機管理檔案、瀏覽相簿、播放影音、備份照片和影片，也能管理網路共享、同步和攝影機。檔案會存在你指定的電腦資料夾中。

**[最新版本](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [官方網站](https://flashnas.tech/zh-Hant/) · [教學影片](https://flashnas.tech/zh-Hant/tutorials/)

<p align="center"><a href="https://flashnas.tech/zh-Hant/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <strong>繁體中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## 下載與安裝 · v5.0.7

| 平台 | 安裝檔 | 安裝時另行下載 | 首次下載總量 | 解壓後大小 |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>僅支援 Apple 晶片，未提供 Intel Mac 安裝程式。 | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · 建議使用 Windows 11<br>Windows 10 相容性尚未確認 | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 安裝指令碼 · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(建議)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **App Store 上架中。** | — | — | — |

解壓後大小僅計算程式檔案，實際磁碟用量依系統與資料而異。

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — 開啟磁碟映像檔，將 FlashNAS 拖到「應用程式」。程式已簽署並通過 Apple 公證。
- **Windows** — 安裝程式未簽署，執行前請核對 SHA-256。
- **Android** — 開啟 APK 並點選「安裝」。

主機服務啟動後，手機連上同一家用網路，用 App 掃描連線碼（不是下載碼），依提示建立首個管理員帳號。主機在「軟體更新」中檢查更新，Android 在 App 內檢查更新。

### Microsoft Edge 無法下載，或 Windows 顯示警告？

![Microsoft Edge 無法下載，或 Windows 顯示警告？](../windows-install-5.0.7.png)

1. 此安裝程式尚未簽署。在 Edge 按 Ctrl+J 檢視下載記錄。僅當提示此處的官方檔案不常下載時，選取「其他選項 → 保留 → 顯示更多 → 仍要保留」。請保持 SmartScreen 開啟。
2. 在下載資料夾開啟 PowerShell 並執行以下命令。若結果不是 `True`、偵測到威脅或系統管理員禁止執行，請停止安裝。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

核對通過後，若 SmartScreen 僅提示無法辨識應用程式，可選取「其他資訊 → 仍要執行」。若無此選項請停止。

[重新下載 Windows 安裝程式](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### Windows 主機新增攝影機後沒有畫面？

先在手機播放一次。在「工作管理員 → 詳細資料」以滑鼠右鍵按一下 `go2rtc.exe`，開啟檔案位置。到「Windows 安全性 → 防火牆與網路保護 → 允許應用程式通過防火牆 → 變更設定」，核對路徑。清單中沒有時，選取「允許其他應用程式」加入剛找到的檔案。僅在可信任的家用網路勾選「私人」，不要勾選「公用」。手機連到同一網路後重試。

### Debian 13 (Trixie) · ARM64

**安裝前準備** — 請使用 systemd 啟動。若缺少基本工具，請用 `su -` 切換到 root 執行以下指令，或在每條指令前加上 `sudo`。工具齊全可略過。

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**指令碼自動安裝或修復 (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

若 APT 失敗，請查看畫面提示的記錄，解決套件問題後重新執行原指令。 `/var/log/flashnas-apt-*.log`

**線上安裝，只下載指令碼 · 建議**

```sh
sudo bash ./install-5.0.7-16.sh
```

**本機安裝，將兩個檔案放在同一資料夾**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

指令碼會下載並驗證安裝檔，指定本機檔案時不會重複下載。兩種方式都會透過指令碼使用 APT 補裝缺少的 FFmpeg 等媒體工具。直接執行 `.run` 時，若缺少工具，安裝就會停止。全新安裝的服務以 root 身分執行。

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

日常遠端查看，中國大陸建議用 ZeroNews，中國大陸以外建議用 ngrok。傳輸大型檔案優先試 Tailcat 直連。

請自行設定 Cloudflare Tunnel 和網域。手機端沒有 Cloudflare 設定入口，請在「自訂位址」加入設定好的 HTTPS 位址。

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

<details>
<summary>元件 · 來源 · 授權</summary>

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
| ZeroNews 4.1.6 | [官網下載 · zeronews.cc](https://zeronews.cc/download) | [商業軟體 · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [官網下載 · bin.ngrok.com](https://ngrok.com/download) | [商業軟體 · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

Windows 版使用 Gyan 提供的原版 FFmpeg 和 FFprobe。FlashNAS 為 ImageMagick 加入的 `vcomp140.dll` 與微軟 x64 執行階段套件中的同名檔案完全相同。

</details>

<a name="development"></a>
<a name="license"></a>

## 行動裝置端原始碼與授權

行動裝置端原始碼採用 [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) 授權，主機軟體另行授權。

[第三方軟體與授權](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
