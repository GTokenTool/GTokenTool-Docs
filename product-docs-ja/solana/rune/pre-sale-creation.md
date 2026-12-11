# Solana プレセールの作成

## 概要

* **機能**：Solana 上の**トークン公正発行 / プレセール設定ツール**です。トークンの販売ルールを設定し、配布を自動で実行します。
* **主要パラメータの考え方**：
  * **価格**：「1 口の価格（SOL）」と「1 口の数量（トークン）」を設定します。
  * **総量**：「総口数」を設定します。ウォレット残高が「総口数 × 1 口の数量」以上である必要があります。
  * **購入制限**：「1 アドレスあたりの購入上限」口数を設定し、大口による買い占めを防ぎます。
  * **モード**：スイッチで切り替えます。**オン**＝スポット販売（支払いと同時に着金）、**オフ**＝プレセール（手動または後日配布）。
* **前提条件**：トークンアドレスを保有し、配布に足るトークンと、ガス代用の SOL をウォレットに入れておく必要があります。

## 動画チュートリアル

{% embed url="https://youtu.be/yozU3RQlW3I" %}

## プレセール作成の手順

### 1. ウォレットを接続

SOL プレセール作成リンク：[https://sol.gtokentool.com/zh-CN/presale](https://sol.gtokentool.com/zh-CN/presale)

Runes 作成ページに入り、右上の「`Connect`」をクリックしてウォレットを接続し、Main ネットワークのノードを選択します。ここではテストネットで説明します。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-04-35.png" alt=""><figcaption><p>ウォレットを接続してネットワークを選択</p></figcaption></figure>

### 2. パラメータを入力

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-10-27.png" alt=""><figcaption><p>パラメータを入力</p></figcaption></figure>

**名称：**作成するテーマの名称を設定します。

**トークンアドレス：**プレセール対象トークンのアドレスを入力します。手数料付きトークンには対応していません。

**1 口の価格（SOL）：**各口の価格を設定します。倍率を付けた設定にも対応しています。

**1 口の数量：**各口で受け取れるトークン数を設定します。

**総口数：**プレセールの総口数を設定します。アカウントに十分なトークン（総口数 × 1 口の数量）がないと作成に失敗し、損失は自己負担となります。

**1 アドレスあたりの購入上限：**各アドレスが購入できる最大口数を制限します。

**リアルタイムでトークン取得：**オンをオンにすると Runes、オフにするとプレセールです。

### 3. 「確定」をクリックしてプレセールを作成

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-13-17.png" alt=""><figcaption><p>1 回目のウォレット確認</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-14-53.png" alt=""><figcaption><p>2 回目のウォレット確認</p></figcaption></figure>

作成に成功すると「作成成功」の通知が表示されます。その後、「`Runes の管理`」でプレセールの状況を確認できます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-15-08.png" alt=""><figcaption><p>作成成功の通知</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-16-41.png" alt=""><figcaption><p>Runes 一覧</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-17-20.png" alt=""><figcaption><p>Runes の確認</p></figcaption></figure>

## よくある質問

### Q: 作成した Runes はどこで確認できますか？

**A:** [Runes の管理](https://sol.gtokentool.com/zh-CN/presale/managementPresale) ページで確認できます。対応するウォレットを接続してください。

### Q: 作成後に名称や供給量を変更できますか？

**A:** オンチェーンに載った後は変更できません。

### Q: 作成の料金はいくらですか？

**A:** 作成には Solana の取引実行費用として約 0.5 SOL が必要で、販売 1 口ごとに収益の 2% を徴収します。

### GTokenTool へのリンク <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
