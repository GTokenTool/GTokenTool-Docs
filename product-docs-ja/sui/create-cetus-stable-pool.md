---
description: Sui で Cetus 流動性プールを作成：トークンペア、初期価格、追加数量を設定します。
---

# Sui で Cetus ステーブルプールを作成

GTokenTool の流動性作成ツールは、Cetus 上でトークンの流動性プールを作成します。ウォレットを接続し、基軸トークンと対象トークンを選び、初期価格と追加数量を入力して確認し、ウォレットで署名すればプールが作成され流動性が注入されます。

プラットフォームのサービス料は **1 SUI / 件** で、Cetus 公式のプール作成費とネットワーク Gas は別途です。

## 動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備

1. Sui Wallet（現名称 Slush）をインストール：[Sui Wallet のインストールと使い方](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. ウォレットに **2 種類のトークン**（基軸トークンと対象トークン）と十分な SUI。
3. ウォレットの両トークン残高が十分であることを確認。不足すると追加に失敗します。

## 操作手順

### 1. 流動性作成を開いてウォレットを接続

流動性作成：[https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

右上でネットワークが「メインネット」であることを確認し、「ウォレットを接続」をクリック。Sui Wallet（Slush）を推奨します。

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="右上でウォレットを接続"><figcaption><p>右上でメインネットを確認し「ウォレットを接続」</p></figcaption></figure>

### 2. 基軸トークンと対象トークンを選択

* **対象トークン**：発行またはプールに追加するトークンを選択（ウォレット接続後、ウォレットのトークンから選択）。
* **基軸トークン**：基軸トークンのドロップダウンから SUI、USDC、USDT を選択。

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="トークンペアを選択"><figcaption><p>トークンペア：対象トークンと基軸トークン</p></figcaption></figure>

### 3. 初期価格を設定

「開始価格」は、対象トークン 1 個が基軸トークンいくつに相当するかを表します。たとえば `0.001` と入力すると、対象トークン 1 個が基軸トークン 0.001 個の価格になります。

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="初期価格を設定"><figcaption><p>開始価格：対象トークン 1 個に対応する基軸トークン数量</p></figcaption></figure>

### 4. 追加数量を入力

基軸トークンの数量を入力すると、対象トークンの数量が初期価格から自動計算されます。20% / 50% / 80% / 100% のクイック比率も使えます。

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="追加数量を入力"><figcaption><p>追加数量：基軸トークン数量を入力すると対象トークンが自動計算</p></figcaption></figure>

### 5. 「作成」をクリックして署名

トークンペア、初期価格、数量、ページ表示の「費用 1 SUI」を確認し、作成ボタンをクリックしてウォレットで取引を確認し、プール作成費用を支払います。

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="作成と費用"><figcaption><p>費用 1 SUI を確認し、ボタンをクリックしてウォレットで署名</p></figcaption></figure>

## 結果と注意点

* ページに取引ハッシュが表示され、Suiscan / Cetus でプールを確認できれば作成成功です。
* 初期価格がプールの開始価格を決めます。送信前に確認してください。作成後の価格はプールの取引で決まります。
* 2 種類のトークン双方に十分な残高が必要で、どちらか不足すると失敗します。
* プラットフォームのサービス料は **1 SUI / 件**、Cetus 公式のプール作成費とネットワーク Gas は別途です。ページの案内が基準です。

## よくある質問

### Q: どの種類のプールを作成しますか？

**A:** このツールは Cetus 上で流動性プールを作成します。ページに現在の費用と対応するトークンペアが表示されます。

### Q: 初期価格はどう入力しますか？

**A:** 対象トークン 1 個が基軸トークンいくつに相当するかを入力します。たとえば対象トークン 1 個を 0.01 USDT にするなら 0.01 です。

### Q: プール作成に失敗したら？

**A:** よくある原因は 2 種類のトークン残高不足、初期価格の異常、ネットワーク混雑です。残高を補充し、パラメータを確認して再試行してください。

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
