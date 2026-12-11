---
description: ウォレット内の PumpSwap LP ポジションを一括削除します。選択したポジションごとにサービス料 0.001 SOL。
---

# Solana 流動性の一括削除

GTokenTool の**流動性一括削除**ツールは、現在のウォレットにある **PumpSwap** LP ポジションをスキャンし、複数選択してワンクリックで撤去できます。ロック済みの部分は一括削除の対象外で、満了後にロック管理で処理する必要があります。

プラットフォームのサービス料は **選択したポジションごとに 0.001 SOL**（ページ概要：`サービス料 0.001 SOL × N`）。ネットワーク費は別途です。

## 準備

1. PumpSwap LP を保有するウォレット（[Phantom のインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。**Solana Mainnet**。
2. ポジション数に応じて `0.001 SOL × 数量` + ネットワーク費を用意。
3. PumpSwap 以外の単一プールを撤去するだけなら [流動性の削除](remove-liquidity.md) を使ってください。

## 操作手順

### 1. 一括削除ページを開いてウォレットを接続

開きます：[https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="流動性一括削除の空状態"><figcaption><p>流動性の一括削除（ポジション 0 / サービス料 0.001 SOL × 0）</p></figcaption></figure>

### 2. ポジション概要とリストを確認

接続後、LP 残高が 0 より大きい PumpSwap ポジションが一覧表示され、削除可能 / 一部ロック / 全量ロックが区別されます。ロック中の LP は一括削除に入りません。

### 3. 削除するポジションを選択

各ポジションを個別にチェックできます。一括ページは選択したポジションの **全量** LP を撤去し、一部だけ撤去することはできません。部分撤去する場合は単一プール削除ページを使ってください。

### 4. 概要を確認して署名

「選択済み」「サービス料 0.001 SOL × N」を確認して操作をクリックし、ウォレットで確認します。通常、各プールは個別の取引になるため、ウォレットが連続署名を求める場合があります。

## 結果と注意点

* 撤去した SOL とトークンは現在のウォレットへ戻ります。
* ロック中の LP は満了後に [ロック管理](https://sol.gtokentool.com/zh-CN/locks/managementLock) で受け取り / 処理してください。

## よくある質問

### Q: 一部のポジションだけ選べますか？

**A:** 選べます。チェックボックスで複数選択できます。

### Q: なぜ取引が複数になるのですか？

**A:** プールごとに個別にオンチェーンされるためです。ページは 1 件ずつ送信します。

## GTokenTool へのリンク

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
