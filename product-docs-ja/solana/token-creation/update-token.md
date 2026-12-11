---
description: 更新権限を保持している場合に、トークンの名称、シンボル、ロゴ、概要、SNS リンクを変更します。
---

# Solana トークン情報の変更

このチュートリアルでは、発行済みトークンのオンチェーン表示情報（メタデータ）を変更する方法を説明します。トークン名、シンボル、ロゴ、概要、公式サイト、SNS リンクが対象です。ブランド変更、ロゴの差し替え、作成時の入力ミスの修正などでよく使われます。

変更できるかどうかは更新権限（Update Authority）次第です。トークン作成時に更新権限を放棄しておらず、現在接続しているウォレットがその権限を持っている場合のみ変更できます。権限を放棄すると、情報は変更できなくなります。

## 動画チュートリアル

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## 準備

1. このトークンの更新権限を持つ Solana ウォレット。
2. 手数料を支払える SOL。トークン情報の更新には 0.05 SOL が必要です。
3. 変更するトークンアドレスと、新しい名称、シンボル、ロゴなどの資料。

## 操作手順

### 1. トークン更新ページを開いてウォレットを接続

トークン更新ページを開きます：[https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

ウォレットを接続し、ネットワークノードで **Main**（メインネット）を選択します。

<figure><img src="../../.gitbook/assets/en-soltok-meta-connect-modal.png" alt=""><figcaption><p>ウォレットを接続してメインネットを選択</p></figcaption></figure>

### 2. トークンを入力して更新権限の有無を確認

トークンアドレスを入力すると、ページがそのトークンの現在の情報を読み込んで表示します。

<figure><img src="../../.gitbook/assets/en-soltok-meta-loaded.png" alt=""><figcaption><p>トークンを入力して情報を読み込む</p></figcaption></figure>

現在のウォレットに更新権限がない場合、ページ下部に変更できない旨が表示されます。その場合は更新権限を持つウォレットに切り替えてください。更新権限がすでに放棄されている場合、そのトークンの情報は変更できません。

<figure><img src="../../.gitbook/assets/en-soltok-meta-no-authority.png" alt=""><figcaption><p>権限がない場合の表示</p></figcaption></figure>

### 3. 新しいトークン資料を入力

更新権限があることを確認したら、必要に応じて更新後の情報を入力します。

**トークン名**：トークンの名称（例 GTEST）。英語、中国語、または混在に対応し、最大 32 文字です。

**シンボル**：トークンの略称（例 GTT）。英語、中国語、または混在に対応し、最大 10 文字です。

**ロゴ**：ウォレットなどに表示されるトークン画像。2 MB 以下です。

以下は任意項目です。

**概要（任意）**：トークンの概要。

**公式サイト**：プロジェクトの公式サイトリンク。

**Telegram**：Telegram リンク。

**X（Twitter）**：X のリンク。

**Discord**：Discord リンク。

### 4. 「確定」をクリックして変更を送信

情報を確認して「確定」をクリックし、ウォレットに取引確認が表示されたら「`Confirm`」をクリックします。

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>ウォレットで確認</p></figcaption></figure>

{% hint style="warning" %}
通常、手数料の引き落としに成功していれば情報の変更も成功しています。手数料は引かれたのにページが変更失敗と表示した場合、繰り返しクリックせず、Solana のエクスプローラーでコントラクトアドレスを検索し、情報が変更済みか確認してください。
{% endhint %}

### 5. 変更されたか確認

ウォレットでトークン情報を確認するか、[Solana エクスプローラー](https://solscan.io/) でトークンアドレスを検索して確認します。

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>オンチェーン情報の比較</p></figcaption></figure>

## 結果と注意点

* Solana エクスプローラーに新しい情報が表示されれば変更成功です。オンチェーンデータは即時更新されますが、ウォレット内の表示はウォレットがデータを再取得するまで待つ必要があります。
* 更新権限を放棄しない限り、理論上は何度でも変更できます。ただしプロジェクトの長期運用を考えると、慎重に操作することをおすすめします。

## よくある質問

### Q: GTokenTool で更新できるトークン情報は？

**A:** トークン名、シンボル、ロゴ、概要、関連リンクなどのメタデータを変更できます。

### Q: トークン情報の更新に手数料はいくらですか？

**A:** 0.05 SOL です。

### Q: 更新はすぐ反映されますか？

**A:** 即時反映されます。オンチェーンデータはすぐ更新されますが、ウォレット内のデータはウォレットが再取得するまで変わりません。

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
