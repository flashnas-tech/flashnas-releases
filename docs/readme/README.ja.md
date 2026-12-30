# FlashNAS Releases

FlashNAS を使えば、自宅のパソコンが NAS になります。iPhone や Android スマートフォンでファイルの管理、アルバムの閲覧、音楽や動画の再生、写真や動画のバックアップができ、ネットワーク共有、同期、カメラも管理できます。ファイルはパソコンの指定したフォルダに保存されます。

<a name="install"></a>

**[ダウンロード](https://flashnas.tech/ja/download/)** · [公式サイト](https://flashnas.tech/ja/) · [▶ FlashNAS の紹介動画を見る](https://flashnas.tech/ja/#overview) · [動画チュートリアル](https://flashnas.tech/ja/tutorials/)

<p align="center"><a href="https://flashnas.tech/ja/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## ダウンロードと検証

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

GitHub Releases で、お使いの OS とプロセッサのアーキテクチャに合ったファイルを選んでください。ダウンロード後、ファイルの SHA-256 ハッシュ値を同じリリースのマニフェストに記載された値と照合してください。一致しない場合はインストールしないでください。

| プラットフォーム | インストール用ファイル · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

以下のコマンドの `FILE` を、ダウンロードしたファイルの名前に置き換えてください。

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
<summary>過去のリリース · 2026-12-28</summary>

### 過去のリリース · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## モバイル版のソースコードとライセンス

モバイル版のソースコードには AGPL-3.0-only が適用されます。ホストソフトウェアには別のライセンスが適用されます。

公式モバイル版の配布パッケージとローカルビルドは、どちらも同じクライアントのソースコード一式を使用します。特定のリリースをビルドするには、対応するタグをチェックアウトし、そのタグに含まれる手順に従ってください。

**アプリの署名** リポジトリには公式リリースの署名鍵や証明書は含まれていません。ご自身の署名資格情報でアプリに署名してからインストールしてください。Android で上書き更新するには互換性のある署名が必要です。iOS の実機にインストールするには、対応するプロビジョニングプロファイルも必要です。

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
