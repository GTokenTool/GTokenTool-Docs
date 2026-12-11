---
description: 同じ「新規アドレス購入」ツール。「購入後にメインウォレットへ戻す」をオフにし、トークンを新規アドレスに残して保有アドレス数を増やします。
---

# Pump 新規アドレス購入（↑Holders）

このページでは「購入後にメインウォレットへ戻す」を**オフ**にした使い方を説明します。購入したトークンは新規アドレスに残り、取引の活発さと独立アドレスでの購入数に加えて、保有アドレス数も増やせます。回収オン（デフォルト ON）の書き方は Pump 新規アドレス購入（↑Makers）を参照してください。[新規アドレス購入](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers) を開けます。ページ下部の費用表示は **0.001 SOL**、ガイドはサービス料 **0.001 SOL / 新規ウォレット** です。

## 準備

1. パソコンまたはスマートフォン、および Solana ウォレットのインストール（[Phantom ウォレットのインストール](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. 資金ウォレットの秘密鍵（公式ページでのみ入力）。
3. 購入するトークンのコントラクトアドレス。
4. 資金ウォレットには入金バッファ、購入金額、チップ、サービス料、ネットワーク費を用意します。回収をオフにすると、新規アドレスにも少量の SOL が予約されます。
5. **費用**：**0.001 SOL**。ガイドは「サービス料 0.001 SOL / 新規ウォレット」。チップの段階は **0.0001 / 0.0003 / 0.0008** SOL。

## 操作手順

### 1. 新規アドレス購入を開く

開きます：[https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

ページタイトルは「新規アドレス購入」です。「購入後にメインウォレットへ戻す」をオフにすると、このページで説明する状態になります。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="新規アドレス購入のページ全体（回収オフ）"><figcaption><p>ここでは「購入後にメインウォレットへ戻す」がオフで、トークンは新規アドレスに残ります</p></figcaption></figure>

### 2. 購入トークンと DEX を選択

「01 購入トークン」にトークンアドレスを入力します。DEX 選択はデフォルトで **Pump** です。これらのコントロールは回収スイッチでは変わりません。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="購入トークンと DEX"><figcaption><p>購入トークンを入力。DEX 選択は Pump と表示</p></figcaption></figure>

### 3. 資金ウォレットを入力

「02 ウォレット」の「秘密鍵」を入力し、「残高を更新」で確認できます。

{% hint style="warning" %}
秘密鍵は公式ページでのみ入力してください。回収をオフにすると新規アドレスがトークンと予約 SOL を保有するため、1 回目の「開始」でダウンロードされる可能性のある表の管理がより重要になります。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="資金ウォレットの空入力"><figcaption><p>資金ウォレットの秘密鍵入力欄。空状態のアドレスと残高は --</p></figcaption></figure>

### 4. 回収をオフにしてパラメータを設定

「03 購入パラメータ」で購入アドレス数、購入金額を設定し、「購入後にメインウォレットへ戻す」を**オフ**にします。オフの説明（原文）：購入したトークンは新規アドレスに残り、取引の活発さと独立アドレスでの購入数を高めつつ、保有アドレス数も増えます。システムは後続の取引や回収に使う少量の SOL を予約します。チップの段階を選択します。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="回収オフ時の購入パラメータ"><figcaption><p>「購入後にメインウォレットへ戻す」をオフにし、購入金額とチップを確認</p></figcaption></figure>

### 5. 「開始」で生成し、取引を確認

現在の画面に「ウォレット生成」ボタンは**ありません**。同等のコントロールは未クリックの「開始」です。注記（原文）：1 回目のクリックで新しいウォレットを生成して表をダウンロードし、2 回目のクリックで確認した後に取引が始まります。費用は **0.001 SOL** です。

ページ内 FAQ には「新規ウォレットの秘密鍵は保存されますか？／いいえ。新しいウォレットはページ内で即時生成され、ログにはアドレスとハッシュだけが表示され、秘密鍵ファイルはエクスポートされません」とあります。ボタン横の説明には 1 回目のクリックで表をダウンロードするとあります。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="未クリックの開始ボタンと表のダウンロード説明"><figcaption><p>未クリックの「開始」と「1 回目のクリックで新しいウォレットを生成して表をダウンロード」の説明。このチュートリアルではボタンをクリックしていません</p></figcaption></figure>

## 結果と注意点

* Makers のチュートリアルとの違いは「購入後にメインウォレットへ戻す」スイッチだけです。
* 回収をオフにすると保有アドレス数が増え、新規アドレスには後続の取引や回収用の少量 SOL を残す必要があります。
* ページ内 FAQ は秘密鍵ファイルをエクスポートしないとし、ボタン説明は 1 回目のクリックで表をダウンロードするとしています。ローカルのダウンロードはご自身で保管してください。

## よくある質問

### Q: Makers のチュートリアルとの違いは？

**A:** 回収スイッチだけです。Makers はデフォルトでオン（トークンがメインウォレットへ戻る）、このページはオフ（トークンが新規アドレスに残る）。費用、DEX、開始ボタンのロジックは同じです。詳しくは Makers のチュートリアルを参照してください。

### Q: 「ウォレット生成」はありますか？

**A:** ありません。「開始」を使ってください。1 回目で生成と表のダウンロード、2 回目の確認後に取引します。

### Q: 秘密鍵はエクスポートされるのですか？

**A:** FAQ は秘密鍵ファイルをエクスポートしないとし、ボタン説明は 1 回目のクリックで表をダウンロードするとしています。ローカルのダウンロードファイルはご自身で保管してください。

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
