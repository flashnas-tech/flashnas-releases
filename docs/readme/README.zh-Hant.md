# FlashNAS Releases

FlashNAS 把家裡的電腦變成 NAS。你可以用 iPhone 或 Android 手機管理檔案、瀏覽相簿、播放影音、備份照片和影片，也能管理網路共享、同步和攝影機。檔案會存在你指定的電腦資料夾中。

<a name="install"></a>

**[下載](https://flashnas.tech/zh-Hant/download/)** · [官方網站](https://flashnas.tech/zh-Hant/) · [▶ 觀看 FlashNAS 介紹影片](https://flashnas.tech/zh-Hant/#overview) · [教學影片](https://flashnas.tech/zh-Hant/tutorials/)

<p align="center"><a href="https://flashnas.tech/zh-Hant/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <strong>繁體中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## 下載與驗證

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

在 GitHub Releases 中選擇符合您作業系統與處理器架構的檔案。下載後，請將檔案的 SHA-256 校驗值與同一版本清單中的值比對。若兩者不符，請勿安裝。

| 平台 | 安裝檔案 · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

請將下列指令中的 `FILE` 替換為已下載的檔案名稱。

```sh
# macOS
shasum -a 256 "FILE"

# Linux
sha256sum "FILE"
```

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "FILE"
```

**Debian 13 · ARM64**

```bash
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

<details>
<summary>歷史發行記錄 · 2026-12-28</summary>

### 歷史發行記錄 · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## 行動裝置端原始碼與授權

行動裝置端原始碼採用 AGPL-3.0-only 授權，主機軟體另行授權。

官方行動版安裝套件與本機建置均使用同一份完整的用戶端原始碼。若要建置特定發行版本，請簽出對應的標籤，並依照該標籤中的說明操作。

**應用程式簽署** 儲存庫未包含官方發行版的簽署金鑰或憑證。請使用自己的簽署憑證簽署應用程式後再安裝。Android 就地更新需要相容的簽章，在 iOS 實體裝置上安裝還需要相符的佈建描述檔。

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
