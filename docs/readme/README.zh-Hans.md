<p align="center"><a href="https://flashnas.tech/zh-Hans/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/zh-Hans/#overview">▶ 观看 FlashNAS 介绍视频 (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

把手机里的照片和视频备份到家里的硬盘。在电脑上安装 FlashNAS 主机，再用 iPhone 或安卓手机连接，选好来源相册和保存位置。家人可以分别备份自己的相册，也可以共享选中的文件夹。

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/zh-Hans/#walkthrough">操作图解</a> &nbsp;·&nbsp; <a href="#development">快速编译</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/zh-Hans/">官网</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">第三方组件</a></p>

<p align="center"><a href="../../README.md">English</a> · <strong>简体中文</strong> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[从源码构建 FlashNAS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md#zh-hans)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [商业授权](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md#zh-hans)

<p align="center"><a href="#first-photo">保存到电脑的第一张照片</a> · <a href="#features">功能</a> · <a href="#install">安装与更新</a> · <a href="#map">仓库地图</a> · <a href="#community">交流与反馈</a></p>

<a name="first-photo"></a>

## 第一张照片，备份到哪里了？

1. **在电脑上安装** Windows 选 x64 安装包。Apple 芯片 Mac 打开 DMG，把应用拖进「应用程序」。新建时选空的系统目录，等到「服务运行中」。照片保存位置稍后在手机上选。
2. **连接主机** 手机和电脑先连上同一个家庭网络。用手机相机扫「APP 下载码」安装应用，再打开 FlashNAS，选择「扫描二维码」，扫电脑上的「连接码」。第一次设置时，创建管理员账号并设置个人文件夹。已有账号可直接登录。
3. **选相册，核对第一张** 在「我的 → 相册备份」允许照片访问，选好来源相册和保存位置，点「立即备份」。完成后，用访达或文件资源管理器打开目标文件夹里的原件。

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="访达展示意大利海岸照片 IMG_0428.jpg，右侧为该文件的信息。" width="100%"></a></p>

> **手机上删了一张照片，硬盘上还在吗？**
>
> 照片备份完成后，从 iPhone 相册里删除它，NAS 上的副本仍会保留。打开备份目录就能找回来。

[看照片存到哪里](https://flashnas.tech/zh-Hans/#get-photo) · [主机设置](https://flashnas.tech/help/server-desktop/zh/) · [手机使用手册](https://flashnas.tech/help/mobile-client/zh/)

<a name="features"></a>

## 功能说明

**Small on purpose. Fast by design.** 在家里的电脑上存文件，用手机 App 查看和管理。App 没有广告，网页版正在开发中。文件存在自己的硬盘上，FlashNAS 不提供云存储，也不运营文件中继服务器，所以不收订阅费。

✓ 支持 · △ 有使用条件 · [查看功能与下载](https://flashnas.tech/zh-Hans/download/#features)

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

<a name="remote"></a>

### △ 远程访问 · 官方版

App 优先走局域网，再尝试已启用的 Tailcat。Tailcat 优先尝试 P2P 直连，无法直连时可能通过公共 DERP 服务器中继加密流量。如果仍连不上，App 会自动切换到你配置的其他线路。请保持 NAS 在线。管理员开启 P2P 后，在家中 Wi-Fi 下登录一次，或导入来源可信的完整连接码。IPv6 直连需两端网络互通。

**其他连接方式** 在中国大陆，推荐使用 ZeroNews，免费版带宽为 1 Mbps。ngrok 免费版每月含 1 GB 出站流量。使用 Cloudflare Tunnel 需要一个由你在 Cloudflare 管理的域名。按需使用自己的账号或令牌，条款和费用以各服务商官网为准。

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### 多台设备与离线浏览

一个 App 可以连接多台 NAS，也能在同一台 NAS 上切换账号。离线后可查看当前账号在手机上缓存的预览。需要原件时，请提前下载。

**全文搜索** 支持 DOCX、XLSX、PPTX、TXT 等格式，以及未加密且能选中文字的 PDF。

**共享与同步** 家人可以用各自的 NAS 账号访问获准使用的共享文件夹。FlashNAS 不生成公开分享链接，也不保留文件的历史版本。文件可在手机与 NAS 之间同步，暂不支持两台 NAS 直接同步。

**选好手机和 NAS 上的文件夹后，修改和删除都会双向同步。**

<details>
<summary><strong>照片存放位置 · 备份条件</strong></summary>

- **下一张还要自己传吗？** 开启「自动备份」后，不用每次点「立即备份」。手机系统允许 App 运行、满足你选的 Wi-Fi 或充电条件时，新照片就会自动传过去。电脑关机或睡眠时无法接收。
- 在页面查看已完成和总数，也可以点击右上角“备份记录”查看具体任务。需要暂停时点“暂停”，之后点“继续”。

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="备份完成与保存位置 · 英文界面" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="来源相册与 Wi-Fi · 中文界面" width="44%"></a></p>

备份完成与保存位置 · 英文界面 · 来源相册与 Wi-Fi · 中文界面

</details>

<details>
<summary><strong>分享文件和传输任务</strong></summary>

- 打开「文件」，进入目标文件夹，点「新增 → 上传文件」。选好文件后查看任务记录，完成后再从目标目录打开。
- 在文件列表长按并勾选文件，点「下载」。Android 用户可以在文件管理器的「下载」中找到文件。若系统弹出位置选择器，按提示选择保存位置。
- 点击文件页顶部的传输图标，或打开“我的 → 任务记录”，查看每个文件的进度和结果。暂停的任务可以继续，失败的任务可以重试。

</details>

<details>
<summary><strong>SMB 文件共享 · WebDAV</strong></summary>

1. 在 FlashNAS 的网络共享页确认 SMB 已启用，记下主机地址和共享名称。
2. Mac 在访达按 ⌘K，填入 SMB 地址。Windows 在文件资源管理器地址栏输入共享路径。
3. 用自己的 NAS 账号登录。家人打开同一共享目录，能看到哪些文件由各自权限决定。

在手机 App 打开“更多 → 网络共享”，找到 WebDAV，复制完整地址。先让手机、访问文件的电脑和 NAS 连接同一个家庭网络。

</details>

<details>
<summary><strong>远程下载</strong></summary>

- 在手机客户端打开远程下载，添加下载链接。
- 选好保存位置再提交。主机接到任务后，手机可以退出，主机需保持联网。
- 在任务列表查看进度，按需暂停或恢复；完成后从目标目录打开文件。

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="远程下载" width="60%"></a></p>

</details>

### 摄像头

用手机看实时画面和回放，摄像头提供兼容音轨时也能听到现场声音。可全天录像或按星期和时段录制，保存到你选择的 NAS 文件夹。每台摄像头可设置保留天数和空间上限，实际时长还取决于码率和可用空间。App 不支持双向对讲、云台控制（PTZ）或移动侦测告警。

[摄像头接入指引](https://flashnas.tech/zh-Hans/camera-compatibility/)

<details>
<summary><strong>查看已保存的录像片段</strong></summary>

- 在手机上选择摄像头、日期和时间，回看已有片段。可保留多久取决于可用空间和码率。
- 门口的录像可以从「全部照片」里收起来。想回看时，打开录像相册就能找到。

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="摄像头录像" width="60%"></a></p>

</details>

<details>
<summary><strong>连接与账号</strong></summary>

- 在电脑上复制连接链接，或从信任的人那里收到链接。在手机连接页选择粘贴，核对显示的设备。
- 用该 NAS 的账号登录。如果提示设备身份不符，请停止并与设备所有者核对，不要在陌生设备上输入密码。

</details>

<a name="privacy"></a>

## 安全与隐私

用 NAS 账号登录，无需注册 FlashNAS 云账号。只有你主动发送诊断日志，支持团队才会收到。

- 照片通过家里的局域网直接写进硬盘。完成首次设置后，即使外网断了或 FlashNAS 官网打不开，只要手机和电脑在家里还能互相连接，就能继续备份、读取文件。
- 清理手机前，先在电脑上打开原件，确认照片完整。备份不会自动清理手机空间。重要照片建议在另一块硬盘上再留一份。

[隐私政策](https://flashnas.tech/zh-Hans/privacy/) · [授权条款](https://flashnas.tech/zh-Hans/terms/)

<a name="install"></a>

## 安装与更新

主机安装包约 16–32 MB，适用于 Windows x64、搭载 Apple 芯片的 Mac 和适配的 Debian 13 ARM64 设备。手机 App 约 30 MB。首次安装会下载必需组件，可选组件按需下载。请保持主机开机、避免休眠，并为备份和录像留足空间。

### 更新与校验

Android 覆盖升级要求签名兼容。请在未安装 FlashNAS 的测试机上验证自行构建的应用，保护已有数据。

- **NAS 主机** 打开电脑端“更多 → 软件更新”，等待检查完成。页面会列出已安装版本和可更新的版本。 需要更新时，先等待手机正在上传或备份的任务完成，再点击“更新并重启”。页面会显示下载和安装进度。
- **Android APK** 在手机打开“我的 → 设置 → 关于”，点击“检查更新”。 发现新版本后，查看版本和更新说明，点击“下载更新”。等待下载完成。
- 校验失败请停止安装。通过商店或 TestFlight 安装的版本，请在原渠道更新。

<a name="cost"></a>

### NAS 主机 · 30 天试用 · 一次买断

管理员完成首次设置后自动开始试用，无需预付，也不会自动扣费。到期未买断，仍可按权限查看、下载和导出已有文件，上传、修改和新增备份会受限。

一份授权同一时间用于一台 NAS。买断的版本可以一直用下去。授权书在本地离线验证，丢失可通过邮箱找回。

[价格与试用](https://flashnas.tech/zh-Hans/pricing/) · [授权条款](https://flashnas.tech/zh-Hans/terms/)

<a name="why"></a>

## 我们为什么要这么做？

我们是 FlashNAS 的开发者。最早写这个软件，是想用好家里现成的电脑和硬盘。

家里的硬盘还有空间，同步的文件、手机里的照片、摄像头的录像，都能放进来。

装一个应用，在已有硬盘上选个文件夹。硬盘不用格式化，也不用配容器或虚拟机，电脑照常用。

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="观看伙伴短片" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">观看伙伴短片</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/zh-Hans/#walkthrough">操作图解 · 6</a></p>

<a name="compare"></a>

## 家里的文件，放在哪里合适？

|  | 专用 NAS | 云盘 | FlashNAS |
| --- | --- | --- | --- |
| 用什么硬件 | 专用机箱和硬盘 | 服务商提供存储 | 已有设备和硬盘 |
| 怎么开始 | 初始化设备和存储 | 登录服务 | 装应用，选文件夹 |
| 文件存在哪 | 家里的 NAS 硬盘 | 服务商的服务器 | 自己选的硬盘目录 |
| 持续费用 | 电费、硬盘及可选服务 | 按容量和套餐计费 | 主机电费与硬盘，无 FlashNAS 订阅费 |

FlashNAS 专注备份、共享、同步与录像。虚拟机、容器商店和多盘 RAID 管理由你已有的系统和工具负责。

<a name="community"></a>

## 交流与反馈

在手机上打开「我的 → 联系我们」。写下发生时间、操作和提示，例如备份停在哪张照片。

请勿公开连接码、日志原件或私人照片。涉及安全的问题请通过官网私下报告。

[报告安全问题](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md#zh-hans)

<p><a href="https://flashnas.tech/zh-Hans/support/">联系我们</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### 合作与第三方组件

媒体处理用 FFmpeg，目录同步用 Syncthing，远程下载用 Gopeed，摄像头视频流用 go2rtc。FlashNAS 做的是账号、权限、文件操作和界面，把这些工具接进同一套家庭存储体验。

[联系我们](https://flashnas.tech/zh-Hans/support/) · [第三方许可](https://flashnas.tech/zh-Hans/licenses/) · [第三方组件](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## 从源码构建 FlashNAS

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## 仓库地图

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · 使用许可

**自有代码** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

你可以使用、修改、分发 FlashNAS Mobile 自有代码，也可以商用。分发程序时请按协议提供对应源码。若你修改后的版本支持网络交互，请向所有与它远程交互的用户显著提供免费获取该版本对应源码的途径。

**[商业授权](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md#zh-hans)** 遵守 AGPL 即可商用。闭源集成、设备预装或 OEM 定制如需其他条款，欢迎洽谈。

**[品牌使用政策](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md#zh-hans)** FlashNAS 名称和标志的使用遵循品牌使用政策。第三方组件遵循各自的许可。

[源码许可](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [第三方组件](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [贡献指南](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md#zh-hans) · [贡献者授权协议](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md#zh-hans) · [报告安全问题](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md#zh-hans)
