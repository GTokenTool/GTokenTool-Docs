---
description: Uniswap V2 で流動性を作成・追加。両側の数量設定、承認、確認の手順を解説します。
---

# Uniswap V2 の流動性追加・削除

Uniswap V2 は自動マーケットメイカー（AMM）方式です。2 種類のトークンを比率どおりにプールへ預けると LP トークンを受け取り、取引手数料を獲得できます。配当や送金税などの仕組みを持つトークンは、基本的に V2 プールに追加します。

## 準備

1. EVM ウォレット（[MetaMask のインストール手順](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)）を用意し、Ethereum に切り替えます。
2. ウォレットにガス代用の ETH と、プールに入れる 2 種類のトークンを用意します。
3. トークンのコントラクトアドレスと基軸トークン（ETH や USDT などの標準トークン）。
4. 両側の数量と初期価格を決めておきます。

## 操作手順

### 1. Uniswap のプールページを開いてウォレットを接続

開きます：[https://app.uniswap.org/pool](https://app.uniswap.org/pool)

「Pool」をクリックし、ウォレットを接続します。

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>プールページを開く</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>ウォレットを接続</p></figcaption></figure>

### 2. V2 プールを選択

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>V2 を選択</p></figcaption></figure>

### 3. プールを作成、または V2 流動性を追加

V2 ページを開くと、追加済みの流動性が表示されます。ない場合は「No liquidity found」と表示されます。

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>ペア作成または V2 流動性の追加</p></figcaption></figure>

* **Create pair**：新しいペアを作成します。初回の追加はこちらを選びます。
* **Import pool**：既存のプールを読み込みます。
* **Add V2 liquidity**：既存プールに流動性を追加します。

### 4. トークンを選択して価格比率を設定

コントラクトアドレスからトークンを検索し、ETH（または他の基軸トークン）とペアにします。

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>コントラクトアドレスでトークンを選択</p></figcaption></figure>

両側の数量を入力します。比率が初期価格を決めます。

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>両側の数量を入力</p></figcaption></figure>

### 5. 承認して確認

「Approve」をクリックし、ウォレットで承認します。続いて「Supply」をクリックし、ウォレットで追加を確認します。2 つのステップが完了すると、LP トークンがウォレットに入ります。

## 結果と注意点

* 追加に成功すると LP トークンを受け取り、シェアに応じてこのペアの手数料を獲得できます。
* あるトークンの初回追加時には承認が必要です。同じトークンの追加では、通常は再承認不要です。
* 撤去時は現在の比率で 2 種類のトークンを受け取ります。数量は預入時と異なることがあり、インパーマネントロスが発生する場合があります。
* プールがない場合、初回の追加でペアが作成されます。提出前に比率と初期価格を確認してください。
* 各ステップでガス代がかかります。提出前にウォレットで金額とコントラクトアドレスを確認してください。

## よくある質問

### Q: 流動性プールとは何ですか？

**A:** スマートコントラクトにロックされた 2 種類のトークンです。トレーダーはこれを使って売買し、流動性提供者はシェアに応じて手数料を獲得します。

### Q: Uniswap V2 と V3 の違いは？

**A:** V2 は全価格帯を使うため、標準トークンならどれでも追加できます。V3 は集中流動性で、標準トークン向けです。独自の仕組みを持つトークンは V2 に追加してください。

### Q: 追加後に資産はどう変わりますか？

**A:** 2 種類のトークンがプールに入り、LP トークンを受け取ります。価値は価格変動に伴って変化し、償還時は比率どおりに両方の資産を受け取ります。インパーマネントロスが発生する場合があります。

### Q: プールの流動性はどう計算されますか？

**A:** V2 は `x × y = k` です。両側の準備高の積が一定に保たれ、取引によって比率と価格が変わります。

### Q: 追加後はいつでも撤退できますか？

**A:** できます。撤去にプラットフォーム手数料はなく、ガス代のみです。現在の比率で 2 種類のトークンを償還します。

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
