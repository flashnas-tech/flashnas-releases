<p align="center"><a href="https://flashnas.tech/ja/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/ja/#overview">▶ FlashNAS の紹介動画を見る (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

FlashNAS は家庭用 NAS ソフトウェアです。パソコンにインストールし、ドライブ上のフォルダを選ぶと、家族の iPhone や Android スマートフォンから自宅の Wi-Fi 経由で写真や動画を直接バックアップできます。専用の NAS 機器もクラウドアカウントも不要です。

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/ja/#walkthrough">図解ガイド</a> &nbsp;·&nbsp; <a href="#development">クイックビルド</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/ja/">ウェブサイト</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">サードパーティ製コンポーネント</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[ソースから FlashNAS をビルドする](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [商用ライセンス](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)

<p align="center"><a href="#first-photo">パソコンに保存した最初の写真</a> · <a href="#features">機能</a> · <a href="#install">インストールと更新</a> · <a href="#map">リポジトリの構成</a> · <a href="#community">コミュニティとフィードバック</a></p>

<a name="first-photo"></a>

## 最初の写真はどこに保存される？

1. **パソコンにインストール** Windows は x64 を選びます。Apple シリコン搭載 Mac は DMG を開いてアプリを「アプリケーション」にドラッグします。新規の場合は空のシステムフォルダを選び、サービスの起動を待ちます。写真の保存先は後でスマホから選びます。
2. **2 つのコードを使い分ける** 未インストールなら Mac の「アプリ入手用 QR」をスマホのカメラで読み取ります。インストール後は同じネットワークに接続し、Mac の「接続コード」を FlashNAS APP の「QR コードをスキャン」で読み取ります。初回は管理者アカウントと個人フォルダを作成します。既存の方はログインします。
3. **アルバムをバックアップ** 「私 → アルバムバックアップ」で写真へのアクセスを許可し、アルバムと保存先を選んで「今すぐバックアップ」をタップ。完了後に Finder またはエクスプローラーで原本を開きます。

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="Finder で IMG_0428.jpg の詳細を表示。" width="100%"></a></p>

> **iPhone で写真を削除すると？**
>
> バックアップ完了後に iPhone のアルバムから写真を削除しても、NAS のバックアップフォルダにはコピーが残ります。

[写真の保存先を見る](https://flashnas.tech/ja/#get-photo) · [ホストの設定](https://flashnas.tech/help/server-desktop/ja/) · [スマホの使い方](https://flashnas.tech/help/mobile-client/ja/)

<a name="features"></a>

## 機能

**Small on purpose. Fast by design.** 自宅のパソコンにファイルを保存し、広告のないスマホアプリで管理できます。Web 版も開発中です。ファイルはご自身のドライブに保存されます。FlashNAS はクラウドストレージやファイルの中継サービスを運営していないため、月額・年額の利用料はかかりません。

✓ 対応 · △ 条件付きで対応 · [機能とダウンロード](https://flashnas.tech/ja/download/#features)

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

<a name="remote"></a>

### △ リモートアクセス · 公式版

アプリはまずローカルネットワークを試し、次に有効な場合は Tailcat を使います。Tailcat は P2P 直接接続を優先し、必要に応じて公開 DERP サーバー経由で暗号化された通信を中継します。接続できないときは設定済みの別の経路に自動で切り替わります。NAS をオンラインに保ち、管理者が P2P を有効にした後、自宅の Wi-Fi で一度ログインするか、信頼できる提供元の完全な接続コードを読み込んでください。IPv6 直接接続には双方のネットワークが相互に通信できる必要があります。

**その他の接続方法** ZeroNews、ngrok、Cloudflare Tunnel を選べます。ngrok の無料プランは月 1 GB までの送信データを含みます。Cloudflare Tunnel には Cloudflare で管理するドメインが必要です。ご自身のアカウントまたはトークンを使ってください。料金と条件は各社の規定に従います。

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### 複数の端末とオフライン閲覧

複数の NAS に接続し、それぞれでアカウントを切り替えられます。オフラインでも現在のアカウントでスマホにキャッシュしたプレビューを閲覧できます。元のファイルは事前にダウンロードしてください。

**文書の全文検索** DOCX、XLSX、PPTX、TXT のほか、暗号化されておらず文字を選択できる PDF の本文を検索できます。

**共有と同期** 家族の NAS アカウントごとに共有フォルダへのアクセスを許可できます。公開リンクの作成や変更履歴の保存には対応していません。スマホと NAS の間で同期できます。NAS 同士の直接同期には現在対応していません。

**スマホと NAS でフォルダをそれぞれ選びます。変更と削除は双方向に反映されます。**

<details>
<summary><strong>写真の保存先 · バックアップ条件</strong></summary>

- **次の写真は？** 「自動バックアップ」を有効にします。スマホがアプリの実行を許可し、Wi-Fi や充電の条件を満たすと転送されます。電源オフやスリープ中のパソコンは受信できません。
- ページで完了数と総数を確認できます。また、右上の"バックアップ記録"をクリックして具体的なタスクを確認できます。一時停止する場合は"一時停止"をクリックし、その後"再開"をクリックします。

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="保存先 · 英語画面" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="アルバムと Wi-Fi · 中国語画面" width="44%"></a></p>

保存先 · 英語画面 · アルバムと Wi-Fi · 中国語画面

</details>

<details>
<summary><strong>ファイル共有と転送</strong></summary>

- 保存先を開き「ファイル → 追加 → ファイルのアップロード」でファイルを選びます。転送履歴を確認し、保存先で開きます。
- 携帯電話へのダウンロード：ファイルリストでファイルを長押しして選択状態にし、必要なファイルを勾选し、"ダウンロード"をクリックします。Android ではダウンロードが完了すると、携帯電話のファイル管理アプリの"ダウンロード"フォルダで見つかります。保存場所を選択するシステム要件には、指示に従って選択してください。
- ファイルページの上部の転送アイコンをクリックするか、"私 → タスク記録"を開き、各ファイルの進捗と結果を確認します。一時停止されたタスクは再開でき、失敗したタスクは再試行できます。

</details>

<details>
<summary><strong>SMB ファイル共有 · WebDAV</strong></summary>

1. ネットワーク共有で SMB が有効か確認し、ホストのアドレスと共有名を控えます。
2. Mac は Finder で ⌘K を押して SMB アドレスを入力します。Windows はエクスプローラーのアドレスバーに共有パスを入力します。
3. 自分の NAS アカウントでログインします。開けるファイルは各自の権限で決まります。

スマホアプリで「もっと → ネットワーク共有」を開き、WebDAV を見つけて完全なアドレスをコピーします。まず、スマホ、ファイルにアクセスするコンピュータ、NAS を同じ家庭ネットワークに接続します。

</details>

<details>
<summary><strong>リモートダウンロード</strong></summary>

- スマホのリモートダウンロードにリンクを追加します。
- 保存先を選んで送信します。NAS が受け付けたらアプリを閉じても構いません。ホストはオンラインにします。
- 一覧で進捗を確認し、必要に応じて一時停止や再開をします。完了後に保存先で開きます。

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="リモートダウンロード" width="60%"></a></p>

</details>

### カメラ

ライブ映像と録画を視聴できます。カメラが対応する音声を送れば音も聞けます。常時録画または曜日と時間を指定した録画を選び、NAS 上の指定フォルダに保存します。保存日数と容量の上限はカメラごとに設定できます。実際の保存期間はビットレートと空き容量にも左右されます。双方向通話、PTZ 操作、動体検知通知には対応していません。

[カメラ接続ガイド](https://flashnas.tech/ja/camera-compatibility/)

<details>
<summary><strong>カメラ管理</strong></summary>

- スマホでカメラと日時を指定して再生します。保存期間は空き容量やビットレートで変わります。
- 玄関カメラの録画をすべての写真から非表示にしても、専用のアルバムから見られます。

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="カメラ管理" width="60%"></a></p>

</details>

<details>
<summary><strong>接続とアカウント</strong></summary>

- コンピュータ上で接続リンクをコピーするか、信頼できる人から入手してください。スマートフォンの接続画面で「貼り付け」を選択し、表示されるデバイスを確認してください。
- そのNASのアカウントでサインインしてください。デバイスIDが一致しない場合は、操作を中止し、所有者に確認してください。見覚えのないデバイスにパスワードを入力しないでください。

</details>

<a name="privacy"></a>

## セキュリティとプライバシー

NAS のアカウントでログインできます。FlashNAS のクラウドアカウントは不要です。診断ログはご自身で送信した場合のみサポートに届きます。

- 初期設定後はインターネットや FlashNAS のサイトにつながらなくても、自宅の機器同士が通信できればバックアップやファイル閲覧ができます。
- スマホを整理する前にパソコンで原本を確認してください。バックアップではスマホの写真は消えません。大切なものは別にも保存してください。

[プライバシー](https://flashnas.tech/ja/privacy/) · [利用規約](https://flashnas.tech/ja/terms/)

<a name="install"></a>

## インストールと更新

ホストのインストーラーは約 16–32 MB で、Windows x64、Apple シリコン搭載 Mac、対応する Debian 13 ARM64 端末向けです。スマホアプリは約 30 MB です。必須コンポーネントは初期設定時に、オプションは必要なときにダウンロードします。パソコンの電源を入れたままスリープを避け、バックアップと録画に十分な空き容量を確保してください。

### 更新の確認と検証

Android の更新には互換性のある署名が必要です。既存データを守るため、自分でビルドしたアプリは FlashNAS が入っていないテスト端末でお試しください。

- **NAS サーバー** コンピュータの「その他 → ソフトウェア更新」を開き、チェック完了を待ってください。ページにはインストール済みバージョンと更新可能なバージョンがリストされます。 更新が必要な場合は、まず携帯電話のアップロードまたはバックアップ作業が完了しているのを待ち、その後「更新して再起動」をクリックしてください。ページにはダウンロードとインストールの進捗が表示されます。
- **Android APK** 「私 → 設定 → について」を開き、「更新の確認」をクリックします。 新しいバージョンが見つかった場合、バージョンと更新説明を確認し、「アップデートをダウンロード」をクリックします。ダウンロードが完了するのを待ちます。
- 検証に失敗した場合はインストールを中止してください。ストア版と TestFlight 版は入手先から更新します。

<a name="cost"></a>

### NAS サーバー · 30 日間無料 · 買い切り

管理者が初期設定を終えると始まります。前払いや自動課金はありません。体験終了後もライセンスなしで、権限のあるファイルの閲覧、ダウンロード、書き出しができます。アップロード、編集、新しいバックアップは制限されます。

1 つのライセンスで同時に使える NAS は 1 台です。購入したバージョンは期限なく使い続けられます。NAS が証明書をオフラインで検証します。証明書を紛失した場合はメールで再取得できます。

[料金と無料体験](https://flashnas.tech/ja/pricing/) · [利用規約](https://flashnas.tech/ja/terms/)

<a name="why"></a>

## FlashNAS を作った理由

自宅にあるパソコンとディスクを活用するために FlashNAS を開発しました。

自宅のドライブには、書類や写真、映像を保存できる空き容量がありました。

アプリをインストールしてフォルダを選択。ドライブの初期化や OS の入れ替え、コンテナの設定は不要です。パソコンは普段どおり使えます。

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="仲間の動画を見る" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">仲間の動画を見る</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/ja/#walkthrough">図解ガイド · 6</a></p>

<a name="compare"></a>

## 家族のファイルをどこに保存する？

|  | 専用 NAS | クラウドストレージ | FlashNAS |
| --- | --- | --- | --- |
| 機器 | 専用筐体とドライブ | 事業者のストレージ | 手持ちのパソコンとドライブ |
| 準備 | 専用機を設定 | サービスにログイン | アプリを入れてフォルダを選択 |
| 保存場所 | NAS 内のドライブ | 事業者のサーバー | 自分のドライブ内のフォルダ |
| 維持費 | 電気代、ドライブ、オプション | 契約プランによる | 電気代とドライブ代。FlashNAS の月額料金なし |

FlashNAS は日常のファイル保存に適しています。仮想マシン、コンテナ、RAID の管理には引き続き専用のツールをお使いください。

<a name="community"></a>

## コミュニティとフィードバック

スマートフォンで「私 → お問い合わせ」を開きます。発生時刻、操作内容、表示されたメッセージを記入します。例えば、どの写真でバックアップが止まったかをお知らせください。

接続コード、生のログ、個人の写真は公開しないでください。セキュリティの問題は公式サイトから非公開でご報告ください。

[セキュリティ問題の報告](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)

<p><a href="https://flashnas.tech/ja/support/">サポート</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### 提携とサードパーティ製ソフトウェア

メディア (FFmpeg) · 同期 (Syncthing) · ダウンロード (Gopeed) · カメラ (go2rtc)

[サポート](https://flashnas.tech/ja/support/) · [オープンソース](https://flashnas.tech/ja/licenses/) · [サードパーティ製コンポーネント](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## ソースから FlashNAS をビルドする

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## リポジトリの構成

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · ライセンス

**FlashNAS のコード** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

FlashNAS Mobile 独自のコードは、商用を含めて利用、改変、再配布できます。配布時にはライセンスの定めに従い、対応するソースを提供してください。改変版がネットワーク経由の対話に対応する場合、リモートで対話するすべての利用者に、対応するソースを無償で入手する方法を目立つ形で提示してください。

**[商用ライセンス](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)** AGPL を守れば商用利用できます。非公開製品への組み込み、プリインストール、OEM 向けに別の条件が必要な場合はご相談ください。

**[ブランドポリシー](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md)** FlashNAS の名称とロゴにはブランドポリシーが適用されます。第三者のコンポーネントにはそれぞれのライセンスが適用されます。

[ソースコードのライセンス](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [サードパーティ製コンポーネント](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [貢献ガイド](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md) · [貢献者ライセンス契約](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md) · [セキュリティ問題の報告](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)
