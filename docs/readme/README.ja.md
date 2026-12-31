# FlashNAS Releases

FlashNAS を使えば、自宅のパソコンが NAS になります。iPhone や Android スマートフォンでファイルの管理、アルバムの閲覧、音楽や動画の再生、写真や動画のバックアップができ、ネットワーク共有、同期、カメラも管理できます。ファイルはパソコンの指定したフォルダに保存されます。

**[最新リリース](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [公式サイト](https://flashnas.tech/ja/) · [動画チュートリアル](https://flashnas.tech/ja/tutorials/)

<p align="center"><a href="https://flashnas.tech/ja/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## ダウンロードとインストール · v5.0.7

| 環境 | インストーラー | 追加取得 | 初回合計 | 展開後 |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Apple シリコン搭載 Mac 専用です。Intel Mac 版はありません。 | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 を推奨<br>Windows 10 は動作未確認 | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 インストールスクリプト · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(推奨)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **App Store での公開手続き中です。** | — | — | — |

展開後のサイズはプログラムのみの目安で、実際の使用量は環境により異なります。

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — ディスクイメージを開き、FlashNAS を「アプリケーション」にドラッグします。署名済みで Apple の公証を受けています。
- **Windows** — 未署名のため、実行前に SHA-256 を確認してください。
- **Android** — APK を開いて「インストール」をタップします。

サーバーの起動後、同じ家庭内ネットワークでアプリから接続用 QR コード（ダウンロード用ではありません）を読み取り、最初の管理者アカウントを作成します。更新はサーバーの「ソフトウェア更新」または Android アプリ内で確認できます。

### Edge でダウンロードがブロックされた、または Windows に警告が表示された場合

![Edge でダウンロードがブロックされた、または Windows に警告が表示された場合](../windows-install-5.0.7.png)

1. このインストーラーには署名がありません。Edge で Ctrl+J を押し、このファイルの警告を確認してください。このリリースのファイルで、ダウンロード数が少ないことだけが警告の理由なら、［その他のオプション］→［保存］→［詳細表示］→［保持する］を選びます。SmartScreen は有効のままにしてください。
2. ダウンロード先のフォルダーで PowerShell を開き、このチェックを実行してください。結果が `True` 以外の場合、脅威が報告された場合、または管理者がファイルをブロックしている場合は中止してください。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

確認済みのファイルに対して発行元が不明という警告だけが表示される場合は、［詳細情報］→［実行］を選びます。［実行］が表示される場合に限ります。

[Windows 用インストーラーを再ダウンロード](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### Windows でカメラの映像が表示されない場合

再生を開始します。タスク マネージャーの［詳細］で `go2rtc.exe` を右クリックし、［ファイルの場所を開く］を選びます。Windows セキュリティの［ファイアウォールとネットワーク保護］→［ファイアウォールによるアプリケーションの許可］→［設定の変更］で、先ほど場所を確認したファイルを選びます。一覧にない場合は［別のアプリの許可］から追加します。信頼できるホーム ネットワークでのみ［プライベート］だけを許可し、同じ Wi-Fi で再度お試しください。

### Debian 13 (Trixie) · ARM64

**インストール前の準備** — systemd で起動してください。基本ツールが不足している場合は root（`su -`）で以下を実行するか、各コマンドの先頭に `sudo` を付けます。導入済みの場合は不要です。

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**必要に応じて自動インストールまたは修復 (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

APT が失敗した場合は表示されたログを確認し、パッケージの問題を解決してから同じスクリプトを再実行してください。 `/var/log/flashnas-apt-*.log`

**オンライン：スクリプトのみ · 推奨**

```sh
sudo bash ./install-5.0.7-16.sh
```

**ローカル：両方のファイルを同じフォルダに保存**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

スクリプトは必要に応じてインストーラーを取得し、検証します。どちらの方法でも、スクリプトが FFmpeg などの不足しているメディアツールを APT でインストールします。`.run` を直接実行すると、必要なツールがない場合に停止します。新規インストールではサーバーは root で動作します。

### メディアツールと第三者のライセンス情報

| コンポーネント | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| 動画処理 · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| 写真のメタデータ · ExifTool | 8.98 MB | 10.90 MB | APT |
| 画像変換 | sips | ImageMagick · 12.29 MB | APT |
| 第三者のライセンス情報 | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac と Windows はインストール時に取得し、Debian はインストーラーに同梱しています。全環境で FlashNAS の更新時に必要に応じて更新します。

### 必要に応じてダウンロード

| 機能 | コンポーネント | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| ファイル同期 | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| カメラのライブ映像と録画 | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| リモートダウンロードの実行 | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| リモートアクセス / P2P 直接接続 | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| リモートアクセス | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| リモートアクセス | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| リモートアクセス | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

日常のリモート閲覧には中国本土では ZeroNews、それ以外では ngrok をお試しください。大容量の転送にはまず Tailcat の直接接続をお勧めします。

Cloudflare Tunnel とドメインはご自身で設定し、HTTPS URL をアプリのカスタムアドレスに追加してください。アプリに Cloudflare の設定画面はありません。

共通の部品は一度だけ取得します。

## 機能

✓ 対応 · △ 条件付きで対応

| NAS ホストの機能 | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS ホスト | ✓ | ✓ | ✓ |
| 写真と動画のバックアップを受信 | ✓ | ✓ | ✓ |
| アルバムとファイルの保存 | ✓ | ✓ | ✓ |
| 全文検索用のインデックス作成 | ✓ | ✓ | ✓ |
| ファイル同期 | ✓ | ✓ | ✓ |
| 複数ユーザーと家族での共有 | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| リモートダウンロードの実行 | ✓ | ✓ | ✓ |
| カメラのライブ映像と録画 | ✓ | ✓ | ✓ |
| リモートアクセス / P2P 直接接続 | △ | △ | △ |

| アプリの機能 | Android | iOS |
| --- | :---: | :---: |
| 写真と動画の自動バックアップ | ✓ | △ |
| アルバム管理 | ✓ | ✓ |
| 動画の再生速度変更と互換再生 | ✓ | ✓ |
| ファイル管理 | ✓ | ✓ |
| 全文検索 | ✓ | ✓ |
| オフライン閲覧 | ✓ | ✓ |
| ファイル同期 | ✓ | △ |
| 複数ユーザーと家族での共有 | ✓ | ✓ |
| 複数の NAS とアカウントの切り替え | ✓ | ✓ |
| NAS でのダウンロードを開始 | ✓ | ✓ |
| カメラのライブ視聴と録画再生 | ✓ | ✓ |
| リモートアクセス / P2P 直接接続 | △ | △ |

**写真も動画もそのまま再生** Android のモーションフォト（Motion Photos）は iPhone で、iPhone の Live Photos は Android で再生できます。動画は再生速度を変えられます。端末に合わせて再生方法を調整し、より滑らかに表示します。開いているフォルダはワンタップでアルバムにできます。

**△ iPhone のバックアップと同期** バックグラウンドでの自動バックアップの実行時期は iOS が決めます。ファイル同期はバックグラウンドで一時停止し、アプリを開くと再開します。どちらの端末でも、同期するフォルダの読み書きを許可してください。

**△ Windows のファイル共有** Windows のファイル共有がポート 445 を使用している場合、FlashNAS の SMB は利用できません。WebDAV は引き続き使えます。

**△ P2P** アプリはまずローカルネットワークを試し、次に有効な場合は Tailcat を使います。Tailcat は P2P 直接接続を優先し、必要に応じて公開 DERP サーバー経由で暗号化された通信を中継します。接続できないときは設定済みの別の経路に自動で切り替わります。NAS をオンラインに保ち、管理者が P2P を有効にした後、自宅の Wi-Fi で一度ログインするか、信頼できる提供元の完全な接続コードを読み込んでください。IPv6 直接接続には双方のネットワークが相互に通信できる必要があります。

<details>
<summary>コンポーネント · 配布元 · ライセンス</summary>

| コンポーネント | 配布元 | ライセンス |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 件のパッチ](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [公式サイトからダウンロード · zeronews.cc](https://zeronews.cc/download) | [商用 · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [公式サイトからダウンロード · bin.ngrok.com](https://ngrok.com/download) | [商用 · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

Windows 版では Gyan が配布する FFmpeg と FFprobe をそのまま使用しています。FlashNAS が ImageMagick 用に追加した `vcomp140.dll` は、Microsoft の x64 ランタイムに含まれる同名ファイルとバイト単位で一致します。

</details>

<a name="development"></a>
<a name="license"></a>

## モバイル版のソースコードとライセンス

モバイル版のソースコードには [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) が適用されます。ホストソフトウェアには別のライセンスが適用されます。

[サードパーティ製ソフトウェアとライセンス](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
