# FlashNAS Releases

FlashNAS 把家里的电脑变成 NAS。用 iPhone 或 Android 手机管理文件、浏览相册、播放影音、备份照片和视频，还能管理网络共享、同步和摄像头。文件保存在你指定的电脑文件夹里。

**[最新版本](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [官网](https://flashnas.tech/zh-Hans/) · [视频教程](https://flashnas.tech/zh-Hans/tutorials/)

<p align="center"><a href="https://flashnas.tech/zh-Hans/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <strong>简体中文</strong> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## 下载与安装 · v5.0.7

| 平台 | 安装文件 | 首装补件 | 首次下载总量 | 解包体积 |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>仅支持 Apple 芯片，未提供 Intel Mac 安装包。 | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · 推荐 Windows 11<br>Windows 10 兼容性尚未确认 | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 安装脚本 · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(推荐)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **App Store 正在上架。** | — | — | — |

解包体积只统计程序文件，实际磁盘占用随系统和数据而变。

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — 打开磁盘映像，将 FlashNAS 拖入“应用程序”。应用已签名并通过 Apple 公证。
- **Windows** — 安装程序未签名，请先核对 SHA-256，再运行。
- **Android** — 打开 APK，点击“安装”。

主机服务启动后，手机连到同一家庭网络，用 App 扫描连接码（不是下载码），按提示创建首个管理员账号。主机在「软件更新」中检查更新，Android 在 App 内检查更新。

### Microsoft Edge 无法下载，或 Windows 提示风险？

![Microsoft Edge 无法下载，或 Windows 提示风险？](../windows-install-5.0.7.png)

1. 此安装包尚未签名。按 Ctrl+J 打开 Edge 下载记录。仅当提示此处下载的官方文件「不常下载」时，选择「更多操作 → 保留 → 显示更多 → 仍然保留」。保持 SmartScreen 开启。
2. 在下载文件夹打开 PowerShell，执行下方命令。结果不是 `True`、检测到威胁或管理员禁止运行时，请停止安装。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

文件核对通过后，如果 SmartScreen 仅提示应用无法识别，可选择「更多信息 → 仍要运行」。若没有该选项，请停止。

[重新下载 Windows 安装包](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### Windows 主机添加摄像头后没有画面？

先在手机上播放一次。电脑打开「任务管理器 → 详细信息」，右键 `go2rtc.exe`，选择「打开文件所在的位置」。打开「Windows 安全中心 → 防火墙和网络保护 → 允许应用通过防火墙 → 更改设置」，核对程序路径。列表中没有时，选「允许其他应用 → 浏览」，添加刚找到的文件。仅在可信家庭网络勾选「专用」，不要勾选「公用」。手机连到同一家庭网络后重试。

### Debian 13 (Trixie) · ARM64

**安装前准备** — 请使用 systemd 启动。若缺少基础工具，先用 `su -` 切换到 root 执行以下命令，或在每条命令前加 `sudo`。工具已齐全可跳过。

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**脚本自动补装或修复 (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

若 APT 失败，请查看屏幕提示的日志，解决软件包问题后重新执行原脚本命令。 `/var/log/flashnas-apt-*.log`

**在线安装，只下载脚本 · 推荐**

```sh
sudo bash ./install-5.0.7-16.sh
```

**本地安装，安装包和脚本放在同一目录**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

脚本自动连接 FlashNAS 下载站，下载并校验安装包。指定本地包时校验后直接使用，不重复下载。两种方式都由脚本通过 APT 补装缺少的 FFmpeg 等媒体工具。直接运行 `.run` 时，缺少工具会导致安装停止。新建系统目录时，服务以 root 身份运行。 请使用交互式终端，准备好 sudo、systemd、Python 3 和可信的 IPv4 局域网。`/var/lib` 可用空间需大于 2 GiB，`/var/tmp` 需能存放安装包。最后在浏览器打开终端显示的管理地址（端口 39101）。

### 媒体工具与第三方许可资料

| 组件 | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| 视频处理 · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| 照片元数据 · ExifTool | 8.98 MB | 10.90 MB | APT |
| 图片转换 | sips | ImageMagick · 12.29 MB | APT |
| 第三方许可资料 | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac 和 Windows 首装时自动下载许可资料。Debian 安装包已含这份资料。三端都会在更新 FlashNAS 时按需补齐或更新。

### 按需下载

| 功能 | 组件 | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| 文件同步 | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| 摄像头实时画面与录制 | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| 执行远程下载 | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| 远程访问 / P2P 直连 | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| 远程访问 | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| 远程访问 | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| 远程访问 | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

日常远程查看，中国大陆建议用 ZeroNews，中国大陆以外建议用 ngrok。传大文件优先试 Tailcat 直连。

Cloudflare Tunnel 和域名需自行配置。手机端没有 Cloudflare 配置入口，请在「自定义地址」中添加已配好的 HTTPS 地址。

FlashNAS Camera Management 负责摄像头管理和录像调度，go2rtc 负责视频流。表中列出两者合计下载量，已安装且版本匹配的组件不会重复下载。

## 功能说明

✓ 支持 · △ 有使用条件

| 主机功能 | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS 主机 | ✓ | ✓ | ✓ |
| 接收照片与视频备份 | ✓ | ✓ | ✓ |
| 相册与文件存储 | ✓ | ✓ | ✓ |
| 全文搜索索引 | ✓ | ✓ | ✓ |
| 文件同步 | ✓ | ✓ | ✓ |
| 多用户与全家共享 | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| 执行远程下载 | ✓ | ✓ | ✓ |
| 摄像头实时画面与录制 | ✓ | ✓ | ✓ |
| 远程访问 / P2P 直连 | △ | △ | △ |

| App 功能 | Android | iOS |
| --- | :---: | :---: |
| 照片与视频自动备份 | ✓ | △ |
| 相册管理 | ✓ | ✓ |
| 视频倍速与兼容播放 | ✓ | ✓ |
| 文件管理 | ✓ | ✓ |
| 全文搜索 | ✓ | ✓ |
| 离线浏览 | ✓ | ✓ |
| 文件同步 | ✓ | △ |
| 多用户与全家共享 | ✓ | ✓ |
| 多台 NAS 与多账号切换 | ✓ | ✓ |
| 发起远程下载 | ✓ | ✓ |
| 摄像头实时查看与回放 | ✓ | ✓ |
| 远程访问 / P2P 直连 | △ | △ |

**照片视频，打开就能看** 安卓拍的动态照片（Motion Photos）能在 iPhone 上播放，iPhone 拍的实况照片（Live Photos）也能在安卓上播放。看视频时可以调节倍速，FlashNAS 会针对不同设备做兼容处理，让播放更流畅。浏览文件夹时，一键就能把当前文件夹转成相册。

**△ iPhone 备份与同步** iOS 决定何时在后台自动备份。文件同步在 App 退到后台时暂停，回到前台后恢复。安卓和 iPhone 都需要所选同步文件夹的读写权限。

**△ Windows 文件共享** 如果 Windows 自带的文件共享占用了 445 端口，FlashNAS 的 SMB 无法使用，WebDAV 不受影响。

**△ P2P** App 优先走局域网，再尝试已启用的 Tailcat。Tailcat 优先尝试 P2P 直连，无法直连时可能通过公共 DERP 服务器中继加密流量。如果仍连不上，App 会自动切换到你配置的其他线路。请保持 NAS 在线。管理员开启 P2P 后，在家中 Wi-Fi 下登录一次，或导入来源可信的完整连接码。IPv6 直连需两端网络互通。

<details>
<summary>组件 · 来源 · 许可</summary>

| 组件 | 来源 | 许可 |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 个补丁](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [官网下载 · zeronews.cc](https://zeronews.cc/download) | [商业软件 · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [官网下载 · bin.ngrok.com](https://ngrok.com/download) | [商业软件 · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

Windows 使用 Gyan 编译的 FFmpeg 和 FFprobe 原版程序，我们没有修改或重新编译。源码包包含 FFmpeg 和配置，尚缺部分依赖源码和完整构建步骤。ImageMagick 的原版文件保持不变，由 FlashNAS 另加微软的 `vcomp140.dll`。该运行库适用微软的独立许可，原始安装来源与再分发授权尚未核实。

Debian 的 Syncthing 使用上游原版二进制文件，由 FlashNAS 打包为 ZIP 按需下载，不通过 APT 安装。go2rtc 1.9.14.5 是我们在上游 1.9.14 基础上加入六个补丁后构建的版本。

</details>

<a name="development"></a>
<a name="license"></a>

## 移动端源码与许可

移动端源码采用 [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) 许可，主机软件另行授权。

[第三方软件与许可](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
