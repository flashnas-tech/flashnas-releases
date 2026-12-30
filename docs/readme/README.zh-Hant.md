<p align="center"><a href="https://flashnas.tech/zh-Hant/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/zh-Hant/#overview">▶ 觀看 FlashNAS 介紹影片 (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

FlashNAS 是一套家用 NAS 軟體。在電腦上安裝後，選好硬碟上的資料夾，全家人的 iPhone 和 Android 手機就能透過家裡的 Wi-Fi 直接把照片和影片備份進去。不必另買 NAS 主機，也不用註冊雲端帳號。

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/zh-Hant/#walkthrough">操作圖解</a> &nbsp;·&nbsp; <a href="#development">快速建置</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/zh-Hant/">官網</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">第三方元件</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <strong>繁體中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[從原始碼建置 FlashNAS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [商業授權](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)

<p align="center"><a href="#first-photo">存進電腦的第一張照片</a> · <a href="#features">功能</a> · <a href="#install">安裝與更新</a> · <a href="#map">儲存庫導覽</a> · <a href="#community">交流與回饋</a></p>

<a name="first-photo"></a>

## 第一張照片備份到哪裡了？

1. **在電腦安裝** Windows 選 x64。Apple 晶片 Mac 開啟 DMG，把程式拖到「應用程式」。新建時選空的系統目錄，等服務啟動。照片存放位置稍後在手機上選。
2. **分清兩種 QR 碼** 尚未安裝？在 Mac 選「APP 下載碼」，用手機相機掃描。安裝後讓兩端連上同一網路。Mac 選「連線碼」，手機在 FlashNAS APP 選「掃描 QR 碼」掃描連線碼。首次使用請建立管理員帳號並設定個人資料夾，已有帳號可直接登入。
3. **備份一個相簿** 到「我 → 相簿備份」，允許存取照片，選來源相簿和目的地，點「立即備份」。完成後用 Finder 或檔案總管開啟原始檔。

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="Finder 顯示 IMG_0428.jpg 與檔案資訊。" width="100%"></a></p>

> **在 iPhone 上刪除照片會怎樣？**
>
> 照片完成備份後，從 iPhone 相簿刪除不會移除 NAS 上的副本。可到備份資料夾找回。

[看看照片存在哪裡](https://flashnas.tech/zh-Hant/#get-photo) · [主機設定](https://flashnas.tech/help/server-desktop/zh-Hant/) · [手機使用手冊](https://flashnas.tech/help/mobile-client/zh-Hant/)

<a name="features"></a>

## 功能說明

**Small on purpose. Fast by design.** 把檔案存在家裡的電腦上，用手機 App 瀏覽和管理。App 沒有廣告，網頁版正在開發中。檔案存放在自己的硬碟上，FlashNAS 不提供雲端儲存，也不營運檔案中繼伺服器，因此不收訂閱費。

✓ 支援 · △ 有使用條件 · [查看功能與下載](https://flashnas.tech/zh-Hant/download/#features)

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

<a name="remote"></a>

### △ 遠端存取 · 官方版

App 先嘗試區域網路，再使用已啟用的 Tailcat。Tailcat 優先嘗試 P2P 直連，無法直連時可能透過公用 DERP 伺服器中繼加密流量。如果仍無法連線，App 會自動切換到你設定的其他路徑。請讓 NAS 保持連線。管理員啟用 P2P 後，用家中 Wi-Fi 登入一次，或匯入來源可信的完整連線碼。IPv6 直連需要兩端網路互通。

**其他連線方式** 在中國大陸，建議使用 ZeroNews，免費方案頻寬為 1 Mbps。ngrok 免費方案每月含 1 GB 輸出流量。Cloudflare Tunnel 需要一個由你在 Cloudflare 管理的網域。視需要使用自己的帳號或權杖，條款與費用以各服務商官網為準。

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### 多台裝置與離線瀏覽

一個 App 可以連接多台 NAS，也能在同一台 NAS 上切換帳號。離線時可查看目前帳號在手機上快取的預覽。若需要原始檔，請先下載。

**全文搜尋** 支援 DOCX、XLSX、PPTX、TXT 等格式，以及未加密且可選取文字的 PDF。

**共享與同步** 家人可用各自的 NAS 帳號存取獲授權的共享資料夾。FlashNAS 不產生公開分享連結，也不保留歷史版本。檔案可在手機與 NAS 之間同步，目前不支援兩台 NAS 直接同步。

**選好手機和 NAS 上的資料夾後，修改和刪除都會雙向同步。**

<details>
<summary><strong>照片儲存位置 · 備份條件</strong></summary>

- **下一張怎麼辦？** 開啟「自動備份」。手機允許 App 執行且符合 Wi-Fi 或充電設定時就會傳送新照片。電腦關機或睡眠時無法接收。
- 在頁面查看已完成和總數，也可以點擊右上角「備份記錄」查看具體任務。需要暫停時點「暫停」，之後點「繼續」。

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="備份目的地 · 英文介面" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="相簿與 Wi-Fi · 簡體中文介面" width="44%"></a></p>

備份目的地 · 英文介面 · 相簿與 Wi-Fi · 簡體中文介面

</details>

<details>
<summary><strong>檔案分享與傳輸</strong></summary>

- 先開啟目的資料夾，用「檔案 → 新增 → 上傳檔案」選檔。查看傳輸紀錄，完成後在目的地開啟。
- 下載到手機：在檔案列表中長按一個檔案進入選擇狀態，勾選需要的檔案，點擊「下載」。Android 下載完成後，可在手機檔案管理軟體的「下載」中找到；系統要求選擇保存位置時，按提示選擇。
- 點擊檔案頁頂部的傳輸圖示，或開啟「我 → 任務記錄」，查看每個檔案的進度與結果。暫停的任務可以繼續，失敗的任務可以重試。

</details>

<details>
<summary><strong>SMB 檔案共享 · WebDAV</strong></summary>

1. 在網路共享頁面確認 SMB 已啟用，記下主機位址與共用名稱。
2. Mac 在 Finder 按 ⌘K 輸入 SMB 位址。Windows 在檔案總管的網址列輸入共用路徑。
3. 用自己的 NAS 帳號登入。每位家人能存取的檔案取決於各自的權限。

在手機 App 中開啟「更多 → 網路共享」，找到 WebDAV，複製完整網址。先讓手機、存取檔案的電腦和 NAS 連接在同一個家庭網路。

</details>

<details>
<summary><strong>遠端下載</strong></summary>

- 在手機開啟遠端下載，新增連結。
- 選取目的地並送出。NAS 接收工作後可關閉 App，主機需保持在線。
- 在工作清單看進度、暫停或繼續。完成後到目的地開啟檔案。

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="遠端下載" width="60%"></a></p>

</details>

### 攝影機

用手機觀看即時影像和回放。攝影機提供相容音軌時，也能聽到現場聲音。可全天錄影或依星期和時段排程，儲存到指定的 NAS 資料夾。每台攝影機可設定保留天數與空間上限，實際保留時間還取決於位元速率和可用空間。App 不支援雙向通話、雲台控制（PTZ）或移動偵測警示。

[攝影機連線指南](https://flashnas.tech/zh-Hant/camera-compatibility/)

<details>
<summary><strong>攝影機管理</strong></summary>

- 在手機選擇攝影機、日期與時間回放。保留時間受可用空間和位元率影響。
- 門口攝影機的錄影可保留在專屬相簿，不必混入所有照片。

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="攝影機管理" width="60%"></a></p>

</details>

<details>
<summary><strong>連線與帳號</strong></summary>

- 在電腦上複製連線連結，或從您信任的人處取得。在手機的連線畫面選擇「貼上」，並檢查顯示的裝置。
- 使用該 NAS 的帳號登入。若裝置身分不符，請停止操作並與擁有者確認。請勿在不熟悉的裝置上輸入密碼。

</details>

<a name="privacy"></a>

## 安全與隱私

使用 NAS 帳號登入即可，無須註冊 FlashNAS 雲端帳號。只有你主動傳送診斷記錄，支援團隊才會收到。

- 完成初次設定後，只要家裡的裝置能互通，即使網際網路中斷或官網無法開啟，也能在區域網路內備份和開啟檔案。
- 清理手機前請先在電腦開啟原始檔。備份不會自動清除手機照片。重要檔案請另存一份。

[隱私權政策](https://flashnas.tech/zh-Hant/privacy/) · [使用條款](https://flashnas.tech/zh-Hant/terms/)

<a name="install"></a>

## 安裝與更新

主機安裝程式約 16–32 MB，適用於 Windows x64、搭載 Apple 晶片的 Mac 和支援的 Debian 13 ARM64 裝置。手機 App 約 30 MB。首次安裝會下載必要元件，選用元件則依需要下載。請讓主機保持開機且不進入睡眠，並為備份與錄影保留足夠空間。

### 檢查與驗證更新

Android 更新需要相容的簽章。請在尚未安裝 FlashNAS 的測試裝置上驗證自行建置的應用程式，以保護現有資料。

- **NAS 服務端** 開啟電腦端「更多 → 軟體更新」，等待檢查完成。頁面會列出已安裝版本和可更新的版本。 需要更新時，先等待手機正在上傳或備份的任務完成，再點擊「更新並重新啟動」。頁面會顯示下載和安裝進度。
- **Android APK** 在手機開啟「我 → 設定 → 關於」，點擊「檢查更新」。 發現新版本後，查看版本和更新說明，點擊「下載更新」。等待下載完成。
- 驗證失敗請停止安裝。透過商店或 TestFlight 安裝的版本，請從原管道更新。

<a name="cost"></a>

### NAS 服務端 · 免費試用 30 天 · 一次買斷

管理員完成初次設定後自動開始試用，無須預付，也不會自動扣款。到期後若未購買，仍可依權限查看、下載和匯出既有檔案，上傳、編輯和新增備份會受限。

每份授權同一時間可用於一台 NAS。買斷的版本可以一直使用。NAS 會在本機離線驗證授權憑證，若遺失可透過電子郵件取回。

[價格與試用](https://flashnas.tech/zh-Hant/pricing/) · [使用條款](https://flashnas.tech/zh-Hant/terms/)

<a name="why"></a>

## 我們為何開發 FlashNAS

我們開發 FlashNAS，是想善用家中現有的電腦和硬碟。

家裡的硬碟還有空間，放得下照片、文件和錄影。

安裝應用程式並選擇資料夾，無須格式化、換系統或設定容器。電腦照常使用。

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="觀看夥伴短片" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">觀看夥伴短片</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/zh-Hant/#walkthrough">操作圖解 · 6</a></p>

<a name="compare"></a>

## 家裡的檔案放哪裡？

|  | 專用 NAS | 雲端硬碟 | FlashNAS |
| --- | --- | --- | --- |
| 硬體 | 另購機箱和硬碟 | 服務商提供儲存空間 | 現有電腦和硬碟 |
| 設定 | 設定專用設備 | 登入服務 | 安裝應用程式並選取資料夾 |
| 檔案位置 | NAS 內的硬碟 | 服務商的伺服器 | 硬碟上的指定資料夾 |
| 後續費用 | 電費、硬碟與選用服務 | 依儲存方案計費 | 主機電費與硬碟，FlashNAS 不收月費 |

FlashNAS 專注於日常儲存。虛擬機器、容器與 RAID 請繼續使用原有工具管理。

<a name="community"></a>

## 交流與回饋

在手機開啟「我 → 聯絡我們」。說明發生時間、操作步驟與提示，例如備份停在哪張照片。

請勿公開連線碼、原始記錄或私人照片。安全問題請透過官網私下回報。

[回報安全問題](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)

<p><a href="https://flashnas.tech/zh-Hant/support/">支援</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### 合作與第三方元件

媒體 (FFmpeg) · 同步 (Syncthing) · 下載 (Gopeed) · 攝影機 (go2rtc)

[支援](https://flashnas.tech/zh-Hant/support/) · [開源授權](https://flashnas.tech/zh-Hant/licenses/) · [第三方元件](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## 從原始碼建置 FlashNAS

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## 儲存庫導覽

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · 使用授權

**自有程式碼** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

你可以使用、修改、散布 FlashNAS Mobile 自有程式碼，也可以商用。散布程式時請依條款提供對應原始碼。若修改版支援網路互動，請醒目地向所有與該版本遠端互動的使用者提供免費取得對應原始碼的途徑。

**[商業授權](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)** 遵守 AGPL 即可商用。若閉源整合、裝置預載或 OEM 客製需要其他條款，歡迎洽談。

**[品牌使用政策](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md)** FlashNAS 名稱與標誌的使用須遵循品牌使用政策。第三方元件遵循各自的授權條款。

[原始碼授權](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [第三方元件](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [貢獻指南](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md) · [貢獻者授權協議](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md) · [回報安全問題](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)
