---
description: 時価総額管理ページの DEX 選択で「Bonk」を選びます。現行に Letsbonk 専用画面はありません。
hidden: true
---

# Letsbonk トークンの Jup 時価総額管理

取引するトークンが Bonk の場所にある場合も、同じ「時価総額管理」ページを使います。「DEX 選択」で「Bonk」を選ぶだけです。現行のドロップダウンに Letsbonk または LetsBonk という名称はなく、Letsbonk 専用の画面もありません。

完全な手順（トークンペアの選択、ウォレットのインポート、4 つのモード、費用、実行ログ）は [Jup 時価総額管理ボット](jup-volume-bot.md) を参照してください。このページでは Bonk の選び方だけを説明します。

## 動画デモ

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## 準備

1. パソコンまたはスマートフォン、および Solana ウォレットのインストール（[Phantom ウォレットのインストール](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 対象トークンのアドレスと、取引を実行するウォレット。そのトークンのプールが Bonk にあることを確認してください。
3. 費用は時価総額管理の他の選択肢と同じです。ウォレット取引 1 回につき 0.001 SOL のプラットフォームサービス料、メンバー価格は 0.0001 SOL。別途ネットワーク費、Gas 優先費、取引所の手数料、スリッページがかかります。
4. 実行中は現在のページを開いたままにしてください。

## 操作手順

### 1. 時価総額管理ページに入る

[https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) を開きます。左ナビは「時価総額」、デフォルト DEX は PumpFun AMM です。[Raydium 入口](raydium-volume-bot.md) から入ることもできます。右上の **Connect** をクリックし、ネットワークが **Solana Mainnet** であることを確認します。本文のスクリーンショットはすべてウォレット未接続の空状態です。

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="時価総額管理ページ。デフォルト DEX は PumpFun AMM"><figcaption><p>時価総額管理ページに入る。Letsbonk 専用の画面ではありません</p></figcaption></figure>

### 2. 「DEX 選択」で「Bonk」を選ぶ

「トークンペア」で「DEX 選択」を開きます。ドロップダウンは全 11 項目で、その中に「Bonk」があり、Letsbonk や LetsBonk はありません。完全なリストは Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、PUMP、PumpFun AMM、BoopFun、Moonit、Meteora、Orca、Believe です。

「Bonk」を選んだら、対象トークンと基軸トークンを選び、「ウォレット一覧」で「ウォレットをインポート」をクリックし、価格押し上げ、売り崩し、出来高生成、サンドイッチ対策出来高生成のいずれかを設定します。これらの手順はメインのチュートリアルと同じなので、ここでは繰り返しません。

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="DEX 選択ドロップダウンに Bonk が見える"><figcaption><p>DEX 選択で「Bonk」を選ぶ。メニューに Letsbonk という名称はない</p></figcaption></figure>

### 3. 時価総額管理の通常手順で開始

パラメータを確認し、「実行ログ」で「開始」をクリックして、現在のページを開いたままにします。価格押し上げの例は [Jup 時価総額管理ボット](jup-volume-bot.md)、サンドイッチ対策出来高生成は [時価総額の防衛・出来高生成](pump.fun-market-cap-anti-pinch-brush-amount.md)、売り崩しとマルチスレッドは [マルチスレッド高速売り崩し](market-cap-multi-threaded-rapid-market-dumping.md) を参照してください。

## 結果と注意点

* Bonk は同じページの「DEX 選択」にある 1 項目で、Letsbonk 専用の製品や別画面ではありません。
* ウォレット取引 1 回につき 0.001 SOL のプラットフォームサービス料、メンバー価格は 0.0001 SOL。別途ネットワーク費、Gas 優先費、取引所の手数料、スリッページがかかります。
* トークンに複数のプールがある場合は該当する DEX を選んでください。場所を間違えると取引失敗や損失につながる場合があります。
* 実行中は現在のページを開いたままにしてください。各取引は実際のオンチェーン取引です。

## よくある質問

### Q: 現行に Letsbonk という DEX はありますか？

**A:** 「DEX 選択」ドロップダウンの名称は「Bonk」で、Letsbonk や LetsBonk はありません。メニューのラベルに従って選んでください。

### Q: Bonk を選ぶとモードや費用は変わりますか？

**A:** 専用のパラメータはありません。4 つのモード、ウォレット一覧、実行ログ、費用は他の DEX オプションと同じです。[Jup 時価総額管理ボット](jup-volume-bot.md) を参照してください。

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
