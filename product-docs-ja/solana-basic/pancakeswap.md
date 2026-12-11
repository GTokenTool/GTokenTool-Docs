---
description: PancakeSwap で V2 流動性を追加・撤去。ウォレット接続、ペア選択、承認、プール撤去までを解説します。
---

# PancakeSwap の流動性追加・削除

PancakeSwap は BSC で最もよく使われる DEX です。このページでは V2 の標準フローで、トークンと BNB・USDT などの基軸トークンをペアにして流動性を追加します。プールの撤去も同じ流動性ページで行えます。

## 準備

1. EVM ウォレット（[MetaMask のインストール手順](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)）を用意し、BSC に切り替えます。
2. ウォレットにガス代用の BNB を少し入れ、プールに入れる 2 種類のトークンを用意します。
3. トークンのコントラクトアドレス。同名の偽トークンを選ばないよう注意してください。
4. 初期価格を決めておきます。V2 プールは両側の入金量の比率で価格が決まります。
5. 送金税・配当・1 アドレスあたりの保有制限があるトークンは V2 のみに追加し、V3 には追加しないでください。

## 操作手順

### 1. ウォレットを接続

PancakeSwap を開きます：[https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc)。右上の「Connect」をクリックします。

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>PancakeSwap を開く</p></figcaption></figure>

MetaMask を選択し、ウォレットで確認します。

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>ウォレットを選択</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>接続完了</p></figcaption></figure>

### 2. 流動性ページを開いて V2 を選択

メニューの「Earn」→「Farms / Liquidity」を開くか、[流動性ポジション](https://pancakeswap.finance/liquidity/positions) を直接開きます。

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>流動性へ移動</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>流動性ポジションのページ</p></figcaption></figure>

「Add Liquidity」をクリックします。

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>流動性を追加</p></figcaption></figure>

### 3. ペアを選択

2 つのトークンを選びます。通常は左に BNB か USDT、右に自分のトークンを選びます。

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>ペアを選択</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>自分のトークンを検索</p></figcaption></figure>

ペアを選んだら、必ず「V2」を選択してください。V3 は標準トークン向けで、独自の仕組みを持つトークンは V2 に追加する必要があります。

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>V2 を選択</p></figcaption></figure>

### 4. 数量を入力し、承認して追加

計画に沿って両側の数量を入力します。2 つの数量の比率が初期価格になります。たとえば 1000 USDT と 1000 トークンなら、上場価格は 1U です。

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>両側の数量を入力</p></figcaption></figure>

USDT と自分のトークンを順に承認します。

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>トークンを承認</p></figcaption></figure>

承認が完了したら「Add」をクリックし、ウォレットで確認します。完了後に流動性ページへ戻ると、プール情報が表示されます。

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>追加完了</p></figcaption></figure>

### 5. 流動性を撤去（プールを撤去）

流動性ページで自分のポジションを開き、「Manage」をクリックします。

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>ポジションを管理</p></figcaption></figure>

「Remove」をクリックします。

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>流動性を削除</p></figcaption></figure>

撤去する割合を選びます。50% で半分、`Max` で 100% です。

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>撤去割合を選択</p></figcaption></figure>

「Approve」をクリックし、ウォレットで承認します。

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>承認</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>ウォレットで確認</p></figcaption></figure>

続いて「Remove」をクリックし、取引を順に確認すると流動性を撤去できます。流動性ページへ戻ると、ポジションは消えています。

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>削除を確認</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>オンチェーン確認待ち</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>完了</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>ウォレットで確認</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>ポジションを撤去済み</p></figcaption></figure>

## 結果と注意点

* 追加に成功すると LP トークンを受け取り、シェアに応じてこのペアの手数料を獲得できます。
* 撤去できるのは自分のシェアだけです。他の人が追加した流動性は撤去できません。
* トークンをプールアドレスへ直接送金しないでください。追加する場合は「Add Liquidity」を使ってください。
* プールが大きいほど取引がスムーズになります。PancakeSwap では 1 回の取引が通常プール準備高の 25% を超えられないため、プールが小さいと「Insufficient liquidity」が出やすくなります。
* 送金税・配当・コールバックがあるトークンは V2 のみです。V3 では正常に動作しない可能性があります。

## よくある質問

### Q: 初回はどれくらいのトークンを追加すればよいですか？

**A:** 決まった要件はなく、トークンエコノミクスと価格計画で決めます。一般的にはプールを 300U または 1 BNB 以上にすると取引がスムーズになります。

### Q: 「Insufficient liquidity」とはどういう意味ですか？

**A:** プールが小さすぎて、1 回の取引量がプールの許容範囲を超えています。金額を減らすか、流動性を追加してプールを大きくしてください。

### Q: 撤去すると他の人の流動性も抜けますか？

**A:** いいえ。自分が持つ LP シェアだけを撤去できます。他の人の分は影響を受けません。

### Q: プールアドレスへ直接送金できますか？

**A:** できません。直接送金はアービトラージ bot に利用されます。必ず PancakeSwap の「Add Liquidity」を使ってください。

### Q: V2 と V3 はどう選びますか？

**A:** 送金税・配当などの仕組みがあるトークンは V2 のみです。V3 は現在、標準トークン向けです。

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
