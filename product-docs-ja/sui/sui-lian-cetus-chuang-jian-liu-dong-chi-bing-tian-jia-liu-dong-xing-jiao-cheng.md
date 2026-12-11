---
description: Sui Cetus で流動性プールを作成：CLMM プールを作成し、初期流動性を注入します。
---

# Sui Cetus で流動性プールを作成して流動性を追加

Cetus は Sui エコシステムの主要な分散型取引所（DEX）で、Uniswap V3 に似た仕組みを採用し、中核プロトコルは CLMM（集中流動性マーケットメイカー）です。この記事では Cetus で流動性プールを作成し、初期流動性を注入する完全な流れを説明します。

注意：Cetus は AMM 資金プールを作成できず、CLMM 資金プールのみ作成できます。

## 動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備

1. Sui Wallet（現名称 Slush）をインストールしてバックアップ済み：[Sui Wallet のインストールと使い方](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. Gas を支払う十分な SUI。
3. トークンペアにする 2 種類のトークンを用意し、初期流動性を注入できる残高であることを確認。

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## 操作手順

### 1. ウォレットを接続

Cetus 公式サイトを開きます：[https://app.cetus.zone/](https://app.cetus.zone/)。右上の「ウォレットを接続」ボタンをクリックします。

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

使用するウォレットアプリを選択します。

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

接続に成功すると右上にウォレットアドレスが表示されます。左上の **Earn** → **Pools** をクリックするか、[https://app.cetus.zone/pools](https://app.cetus.zone/pools) を直接開きます。

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. プール作成ページへ

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. トークンペアを選択

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

トークンペアを編集します。変更したいトークンをクリックして別のトークンを選び、トークンアドレスを入力して検索できます。例では SUI と GToken（自作トークン）を選択しています。

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

選択後、continue をクリックして次へ進みます。

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. 入金数量を選択してプールへ入れる

入金数量を指定します。このトークンは作成完了時にプールへ入れられます。

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

作成をクリックします。

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

設定したプール情報を確認し、問題がなければボタンをクリックします。

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

クリックするとウォレットの取引確認が表示されます。

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

取引を確認すると、プールの作成と流動性の追加が完了します。

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. 新しいプールを確認

最初のページに戻り、トークンアドレスを入力して「すべてのプール」をクリックします。Cetus のフロントエンドは通常、新しいプールの表示に約 3 分かかります。

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

作成したプールの情報を確認できます。

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## 結果と注意点

* 取引を確認するとプールが作成され、取引確認時に流動性が注入されます。
* Cetus は CLMM プールのみ作成できます。AMM プールが必要な場合は他のプラットフォームを使ってください。
* 新しいプールがフロントエンドに表示されるまで約 3 分かかる場合がありますが、正常です。
* この流れは Cetus のサードパーティプラットフォームで完結し、Gas とプール作成ルールは Cetus ページの案内が基準です。

## よくある質問

### Q: AMM プールを作成できないのはなぜ？

**A:** Cetus は CLMM 集中流動性プールのみに対応し、従来の AMM プールには対応していません。AMM プールが必要なら AMM 対応のプラットフォームを使ってください。

### Q: プール作成後にフロントエンドで見つかりません。

**A:** Cetus のフロントエンドには約 3 分の遅延があります。少し待ってからトークンアドレスで再検索してください。

### Q: 入金数量はすぐにプールへ入りますか？

**A:** 入ります。作成取引の確認時に、指定数量のトークンがプールへ入れられます。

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
