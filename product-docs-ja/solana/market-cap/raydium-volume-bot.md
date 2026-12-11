---
description: Raydium 入口から同じ時価総額管理ツールに入ります。デフォルト DEX は Raydium AMM です。
---

# Raydium 時価総額管理ボット

Raydium 入口で開くのは同じ「時価総額管理」ツールで、左ナビが Raydium、右側バーが「本モジュール · Raydium 専用」、デフォルト DEX が Raydium AMM になるだけです。ページタイトルは引き続き「時価総額管理」で、4 つのモード、ウォレット一覧、実行ログは Jup 入口と同じです。トークンペア、モード、費用の詳細は [時価総額管理ボット](jup-volume-bot.md) を参照してください。



## 動画デモ

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## 準備

1. パソコンまたはスマートフォン、および Solana ウォレットのインストール（[Phantom ウォレットのインストール](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 対象トークンのアドレスと、取引を実行するウォレット。
3. インポートするウォレットには、プラットフォームのサービス料、ネットワーク費、Gas 優先費を支払う SOL が必要です。購入時は基軸トークンも十分に用意します。
4. 費用は Jup 入口と同じです。ウォレット取引 1 回につき 0.001 SOL のプラットフォームサービス料、メンバー価格は 0.0001 SOL。別途ネットワーク費、Gas 優先費、取引所の手数料、スリッページがかかります。
5. 実行中は現在のページを開いたままにしてください。

## 操作手順

### 1. Raydium 入口から時価総額管理へ

Raydium 入口を開きます：[https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

左ナビが Raydium、右側バーが「本モジュール · Raydium 専用」、「DEX 選択」がデフォルトで Raydium AMM であることを確認します。右上の **Connect** をクリックし、ネットワークが **Solana Mainnet**、言語が中国語であることを確認します。本文のスクリーンショットはすべてウォレット未接続の空状態です。

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Raydium 入口から時価総額管理へ。デフォルト DEX は Raydium AMM"><figcaption><p>Raydium 入口でもページタイトルは時価総額管理、デフォルト DEX は Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="トークンペア。DEX 選択はデフォルトで Raydium AMM"><figcaption><p>Jup 入口と同じトークンペア領域で、デフォルト DEX だけが Raydium AMM</p></figcaption></figure>

ページに RaydiumV2、RaydiumV3、独立した「プール種別」コントロールはありません。Raydium ファミリー内でプールを変える場合は、「DEX 選択」で Raydium AMM、Raydium CPMM、Raydium CLMM を選び直します。11 項目の完全なリスト、およびページ内説明の「Raydium Auto」とドロップダウンの不一致については [時価総額管理ボット](jup-volume-bot.md) を参照してください。

### 2. トークンペアを選び、ウォレットをインポートしてモードを設定

メインのチュートリアルと同じです。「トークンペア」で対象トークンと基軸トークンを選び、「ウォレット一覧」で「ウォレットをインポート」をクリックし、価格押し上げ、売り崩し、出来高生成、サンドイッチ対策出来高生成のいずれかを選びます。「使用上の注意」も同様に適用されます。スリッページを高くしすぎず、購入を速くしすぎないこと。複数のプールがある場合は該当する DEX を選ぶこと。

### 3. 「開始」をクリックし、ページを開いたままにする

「実行ログ」のボタンも「開始」「停止」「ログをクリア」「流動性プールを確認」で、右側に「費用: 0.001 SOL」と表示されます。「開始」後は現在のページを開いたままにし、終了時は「停止」をクリックします。本文には実行結果のスクリーンショットはなく、「流動性プールを確認」や「すべて売却」もクリックしていません。

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="実行ログ：開始、停止、費用 0.001 SOL"><figcaption><p>Raydium 入口の実行ログは Jup 入口と同じで、費用は 0.001 SOL</p></figcaption></figure>

## 結果と注意点

* これは同じ「時価総額管理」ツールの Raydium 入口で、別製品ではありません。デフォルト DEX は Raydium AMM で、PumpFun AMM ではありません。
* ページに RaydiumV2、RaydiumV3、独立した「プール種別」コントロールはありません。
* ウォレット取引 1 回につき 0.001 SOL のプラットフォームサービス料、メンバー価格は 0.0001 SOL。別途ネットワーク費、Gas 優先費、取引所の手数料、スリッページがかかります。
* 実行中は現在のページを開いたままにしてください。各取引は実際のオンチェーン取引です。

## よくある質問

### Q: 旧アドレス marketManagement は今どこを指しますか？

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` は Jup 入口 `https://sol.gtokentool.com/zh-CN/market/jupMarket` へリダイレクトされます。Raydium 入口から入り、デフォルトで Raydium AMM を選ぶ場合は `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0` を使ってください。

### Q: Raydium V2 や V3 はまだ選べますか？

**A:** 現在のページに RaydiumV2、RaydiumV3、独立した「プール種別」コントロールはありません。「DEX 選択」で Raydium AMM、Raydium CPMM、Raydium CLMM を直接選んでください。

### Q: 費用とモードは Jup のチュートリアルと同じですか？

**A:** 同じです。4 つのモード、ウォレット一覧、実行ログ、費用は同じページにあります。詳しい手順は [Jup 時価総額管理ボット](jup-volume-bot.md) を参照してください。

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
