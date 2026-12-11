---
description: SushiSwap で流動性を追加・削除。ペア選択、手数料率、承認、プール撤去までを解説します。
---

# SushiSwap の流動性追加・削除

SushiSwap は自動マーケットメイカー（AMM）方式の分散型取引所で、流動性の追加と撤去を同じプール画面で行えます。このページでは V2 スタイルのポジションで一連の流れを解説します。

## 準備

1. EVM ウォレット（[MetaMask のインストール手順](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)）。
2. ウォレットにガス代用のネイティブトークンと、プールに入れる 2 種類のトークンを用意します。
3. ネットワークとペアを確認します。SushiSwap は複数のチェーンにデプロイされているため、ネットワークを間違えるとプールが見つかりません。
4. トークンのコントラクトアドレスと基軸トークン。同名の偽トークンを選ばないよう注意してください。

## 操作手順

### 1. プールを開いてウォレットを接続

[https://www.sushi.com/pools](https://www.sushi.com/pools) を開き、`Create Position` をクリックしてウォレットを接続します。

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>SushiSwap のプールを開く</p></figcaption></figure>

### 2. ネットワークとペアを選択

右上のネットワークが正しいことを確認し、流動性を追加する 2 つのトークンを選択します。

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>ネットワークとペアを選択</p></figcaption></figure>

### 3. 手数料と価格帯を選択

資産の種類に応じて手数料率を選び、価格帯を設定します。

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>手数料率と価格帯を選択</p></figcaption></figure>

### 4. 流動性の数量を入力して承認

両側の数量を入力し、画面の案内に従って承認を完了します。

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>数量を入力して承認</p></figcaption></figure>

### 5. プレビューして確認

`Preview` をクリックして内容を確認します。

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>プレビュー</p></figcaption></figure>

確認後 `Add Liquidity` をクリックし、ウォレットで取引を確認します。完了すると LP トークンがウォレットに入ります。

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>流動性を追加</p></figcaption></figure>

### 6. 流動性を撤去

`Pools` → `My Positions` をクリックし、ポジションを開きます。

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>自分のポジション</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>ポジションの詳細</p></figcaption></figure>

`Decrease Liquidity` をクリックします。

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>流動性を減らす</p></figcaption></figure>

撤去する数量を入力し、`Remove` をクリックしてウォレットで確認します。

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>撤去を確認</p></figcaption></figure>

## 結果と注意点

* 追加に成功すると LP トークンを受け取り、シェアに応じてこのペアの手数料を獲得できます。
* 撤去できるのは自分のシェアだけです。他の人の流動性は撤去できません。
* 初回の追加や撤去では通常承認が必要です。以降は再承認不要なことがほとんどです。
* 送金税・配当・コールバックがあるトークンは V2 方式で追加し、V3 の価格帯ポジションは選ばないでください。
* 各ステップでガス代がかかります。提出前にネットワークとコントラクトアドレスを確認してください。

## よくある質問

### Q: SushiSwap はどのチェーンに対応していますか？

**A:** SushiSwap は複数の EVM チェーンにデプロイされています。流動性を追加する前に、右上のネットワークがトークンのチェーンと一致していることを確認してください。

### Q: 撤去時に戻ってくる数量は預入時と同じですか？

**A:** 同じではありません。現在の比率で 2 種類のトークンを受け取るため、数量は価格と手数料収益によって変わります。インパーマネントロスが発生する場合もあります。

### Q: 追加後はいつでも撤去できますか？

**A:** できます。撤去にプラットフォーム手数料はなく、ガス代のみです。

### Q: 自分のポジションが見つからないのはなぜですか？

**A:** まずウォレットアドレス、ネットワーク、プールページが正しいか確認してください。ネットワークやウォレットを間違えるとポジションは表示されません。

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
