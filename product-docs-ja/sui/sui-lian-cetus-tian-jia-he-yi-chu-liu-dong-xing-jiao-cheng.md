---
description: Sui Cetus で流動性を追加・削除：既存プールでポジションを増減します。
---

# Sui Cetus で流動性を追加・削除

この記事では、Cetus の既存流動性プールに流動性を追加または削除する方法を説明します。操作前に、ウォレットが正しいネットワークに接続され、Gas を支払える残高があることを確認してください。

## 動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備

1. Sui Wallet（現名称 Slush）をインストールしてバックアップ済み：[Sui Wallet のインストールと使い方](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. ウォレットをメインネットに切り替え、Gas を支払う十分な SUI を用意。
3. 流動性を追加するトークン、または既にプールにポジションを持っていること。

## 操作手順

### 1. プールを確認

[https://app.cetus.zone/pools](https://app.cetus.zone/pools) を開きます。

{% embed url="https://app.cetus.zone/pools" %}

指定のトークンアドレスを入力し、「すべてのプール」をクリックします。

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

作成したプール情報が表示されるので、その項目をクリックしてプール詳細へ進みます。

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. 流動性を追加

通常はデフォルトのスリッページでかまいません。追加する流動性の数量を選び、流動性追加をクリックし、表示されるウォレットで取引を確認すると追加完了です。

<figure><img src="../.gitbook/assets/en-sui3-cetus-add-amounts.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. 流動性を削除

通常はデフォルトのスリッページでかまいません。指定数量（受け取りたいトークン数量）で削除するか、比率で削除できます。

選択後に下部のボタンをクリックし、ウォレットで取引を確認すると削除完了です。

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## 結果と注意点

* ウォレットで取引を確認すると、追加または削除が即座にオンチェーンされ、Cetus のプールページでポジションの変化を確認できます。
* ウォレットのネットワークがプールのネットワークと一致し、Gas を支払える残高があることを確認してください。
* この流れは Cetus のサードパーティプラットフォームで完結し、スリッページ、手数料ティア、ルールは Cetus ページの案内が基準です。
* 流動性を削除する前に数量と比率を確認してください。オンチェーン取引は確認後に取り消せません。

## よくある質問

### Q: 流動性の追加に失敗したら？

**A:** よくある原因は残高不足、ネットワークの不一致、スリッページが低すぎることです。残高を補充し、ネットワークを切り替えるか、スリッページを適度に上げて再試行してください。

### Q: 一部の流動性だけ削除できますか？

**A:** できます。指定数量または比率での削除に対応しています。

### Q: 受け取るトークン数量が想定と違うのはなぜ？

**A:** プール価格とスリッページの影響を受け、実際の着金はオンチェーン取引結果が基準です。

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
