---
description: Arbitrum の Uniswap V3 で流動性を追加。手数料率、価格帯を設定し、ポジションを確認します。
---

# Arbitrum での流動性追加

Arbitrum は Ethereum の Layer 2 で、ガス代はメインネットより安くなります。Uniswap が Arbitrum にデプロイしているのは V3 です。このページでは Uniswap V3 で集中流動性のポジションを追加します。

## 準備

1. EVM ウォレット（[MetaMask のインストール手順](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)）を用意し、Arbitrum One に切り替えます。
2. ウォレットに Arbitrum のガス代用 ETH と、プールに入れる 2 種類のトークンを用意します。
3. ペア、手数料率のティア、価格帯を決めておきます。
4. 配当や送金税などの仕組みを持つトークンは Uniswap V3 に追加せず、SushiSwap V2 を使ってください。

## 操作手順

### 1. ウォレットを接続して V3 プールを開く

[Uniswap のスワップページ](https://app.uniswap.org/swap?chain=arbitrum) を開き、ウォレットのネットワークを Arbitrum に切り替えて接続し、V3 プールページを開きます。

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Arbitrum ネットワークに接続</p></figcaption></figure>

### 2. 新規ポジションを作成

「New Position」をクリックし、流動性を提供する 2 つのトークンを選択します。

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>新規ポジション</p></figcaption></figure>

### 3. 価格帯を入力

Min Price と Max Price を設定します。帯が狭いほど資金効率は高くなりますが、価格が帯の外に出やすくなります。

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>価格帯を設定</p></figcaption></figure>

### 4. 手数料率を選択

0.05% はステーブルコインペア、0.3% は一般的な資産、1% はマイナーな資産向けです。

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>手数料率を選択</p></figcaption></figure>

### 5. 両側の数量を入力

画面の案内に従って 2 種類のトークンの数量を入力し、比率と推定ポジション情報を確認します。

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>数量を入力</p></figcaption></figure>

### 6. 承認して送信

あるトークンの初回利用時は先に承認が必要です。その後ウォレットで追加を確認します。成功するとポジション NFT がプールページに表示されます。

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>追加を確認</p></figcaption></figure>

流動性の撤去は、同じプールページのポジション管理から行います。

## 結果と注意点

* Arbitrum の Uniswap は V3 のみで、V2 はありません。V2 の仕組みが必要な場合は SushiSwap V2 を使ってください。
* V3 ポジションは NFT です。価格が帯の外に出ると手数料獲得が止まり、片側の資産だけが残ることがあります。
* 配当や送金税などの仕組みを持つトークンは V3 に追加しないでください。正常に動作しない可能性があります。
* 追加・承認・撤去のいずれも Arbitrum のガス代がかかります。提出前にネットワークとコントラクトアドレスを確認してください。

## よくある質問

### Q: Arbitrum に Uniswap V2 がないのはなぜですか？

**A:** Uniswap は Arbitrum に V3 のみをデプロイしています。V2 方式で追加したい場合は、SushiSwap V2 など V2 に対応した DEX を使ってください。

### Q: 価格帯はどう設定しますか？

**A:** 自分の価格見通しに基づいて設定します。狭いほど資金効率は高くなりますが、価格が帯の外に出ると手数料獲得が止まります。広いほど管理は楽ですが資金効率は下がります。

### Q: 撤去後も NFT は残りますか？

**A:** V3 ポジション NFT は残る場合がありますが、非アクティブと表示され、手数料は発生しません。

### Q: 配当付きトークンも追加できますか？

**A:** おすすめしません。Uniswap V3 は標準トークン向けです。独自の仕組みを持つトークンは V2 プールを使ってください。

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
