---
description: Tonkeeper ウォレットのインストール手順
---

# Tonkeeper ウォレットのインストール

Tonkeeper は TON エコシステムで最もよく使われるウォレットの 1 つで、ブラウザ拡張とモバイルアプリに対応します。GTokenTool の TON サイトで発行、一括送金、流動性管理を行うには、まずウォレットをインストールして接続する必要があります。以下、拡張のインストール、ウォレット作成、テストネット切り替えの順に説明します。

## 準備

1. Google Chrome ブラウザ（または他の Chromium 系ブラウザ）。
2. Tonkeeper 公式 Chrome ストアページを開きます：[https://chromewebstore.google.com/detail/omaabbefbmiijedngplfjmnooppbclkk?utm_source=tonkeeper_index](https://chromewebstore.google.com/detail/omaabbefbmiijedngplfjmnooppbclkk?utm_source=tonkeeper_index)。
3. ニーモニックをオフライン保存する場所（紙とペン、またはオフラインのパスワードマネージャー）。

## 操作手順

### 1. Chrome 拡張をインストール

上記のストアリンクを開き、「Chrome に追加」をクリックします。

<figure><img src="../.gitbook/assets/en-ton3-tonkeeper-store.png" alt=""><figcaption></figcaption></figure>

ダイアログが表示されるので、「拡張機能を追加」をクリックします。

<figure><img src="../.gitbook/assets/image (295).png" alt=""><figcaption></figcaption></figure>

右上の拡張機能からピンのアイコンをクリックすると、ウォレットがナビゲーションバーに固定されます。

<figure><img src="../.gitbook/assets/image (296).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (298).png" alt=""><figcaption></figcaption></figure>

### 2. 新しいウォレットを作成

ウォレットをクリックし、開始ボタンをクリックします。

<figure><img src="../.gitbook/assets/image (299).png" alt=""><figcaption></figcaption></figure>

「新しいウォレットをインポート」を選びます。

<figure><img src="../.gitbook/assets/image (300).png" alt="" width="319"><figcaption></figcaption></figure>

新しいページが開き、ウォレットが作成された旨が表示されるので「続行」をクリックします。

<figure><img src="../.gitbook/assets/image (301).png" alt=""><figcaption></figcaption></figure>

ニーモニックをコピーして保存し、「続行」をクリックします。

<figure><img src="../.gitbook/assets/image (303).png" alt=""><figcaption></figcaption></figure>

対応するニーモニックを入力し、「続行」をクリックします。

<figure><img src="../.gitbook/assets/image (304).png" alt=""><figcaption></figcaption></figure>

パスワードを入力し、もう一度繰り返して「続行」をクリックすると作成完了です。

<figure><img src="../.gitbook/assets/image (305).png" alt=""><figcaption></figcaption></figure>

### 3. テストネットに切り替え（任意）

テストネットでテストする場合のみ切り替えます。正式な発行はメインネットのままにしてください。

下図の順に操作します。

（1）ウォレットをクリック、（2）タブバーで設定を見つけてクリック、（3）ページ最下部までスクロールし、このアイコンを 5 回素早くクリック。

<figure><img src="../.gitbook/assets/image (306).png" alt="" width="375"><figcaption></figcaption></figure>

「ネットワークを選択」をクリックすると切り替わります。

<figure><img src="../.gitbook/assets/image (307).png" alt="" width="319"><figcaption></figcaption></figure>

## 結果と注意点

* 右上の拡張バーに Tonkeeper アイコンが表示され、クリックでウォレットが開けばインストール成功です。
* ニーモニックはオフラインの場所にのみ保存し、スクリーンショットを撮ったり、グループへ送ったり、平文のクラウドに置いたりしないでください。
* テストネットとメインネットは別ネットワークで、資産は相互に移動しません。テストネットはテスト専用です。
* インストール後、[ton.gtokentool.com](https://ton.gtokentool.com) に戻り、右上の「ウォレットを接続」→ Wallets → Tonkeeper で、発行、一括送金、流動性管理を始められます。

## よくある質問

### Q: Tonkeeper は TON 公式ウォレットですか？

**A:** Tonkeeper は TON エコシステムで最もよく使われるウォレットの 1 つで、TON Connect に対応しています。GTokenTool の発行や一括送金などのツールは Tonkeeper に接続して使えます。

### Q: ニーモニックを紛失しても復元できますか？

**A:** できません。ニーモニックはウォレットを復元する唯一の証明です。オフラインで保存してください。ニーモニックの漏洩はウォレットの漏洩と同じです。

### Q: テストネットに切り替えるとメインネットの資産が見えません。

**A:** テストネットとメインネットは別ネットワークで、資産は相互に移動しません。メインネットに戻せばメインネットの資産が見えます。

## GTokenTool へのリンク <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram**：[公式グループに参加](https://t.me/gtokentool)
* **X（Twitter）**：[最新情報をフォロー](https://x.com/gtokentool)
* **公式ドキュメント**：[GitBook ドキュメント](https://docs.gtokentool.com/)
* **ソースコード**：[GitHub リポジトリ](https://github.com/GTokenTool/GTokenTool-Docs)
* **動画チュートリアル**：[YouTube チャンネル](https://www.youtube.com/@GTokenTool)

> リスクと免責事項
>
> GTokenTool は、理由の如何を問わず、本告知を随時変更・取消する権利を留保します。事前の通知は行いません。
>
> 本情報は参考目的であり、GTokenTool は本プラットフォーム上のいかなる仮想資産、製品、キャンペーンについても推奨・保証を行いません。仮想資産は価格変動が大きく、取引には大きなリスクが伴います。**慎重に判断してください。**
