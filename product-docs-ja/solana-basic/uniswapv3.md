---
description: Uniswap V3 の集中流動性でポジションを追加・削除。手数料率と価格帯の設定を解説します。
---

# Uniswap V3 の流動性追加・削除

Uniswap V3 は「集中流動性」を採用しています。指定した価格帯の中だけで流動性を提供できるため、資金効率は V2 より高くなりますが、価格が帯の外に出ると手数料の獲得が止まります。配当や送金税などの仕組みを持つトークンは V2 のみに追加し、V3 には追加しないでください。

## 準備

1. EVM ウォレット（[MetaMask のインストール手順](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)）を用意し、対象のネットワークに切り替えます。
2. ウォレットにガス代用のネイティブトークンと、プールに入れる 2 種類のトークンを用意します。
3. ペア、手数料率のティア、価格帯を決めておきます。
4. 独自の仕組み（配当・送金税など）を持つトークンは V3 に追加しないでください。

## 操作手順

### 1. プールを開いて新規ポジションを作成

「Pool」→「+ New Position」をクリックし、2 つのトークンを選択します。

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>V3 ポジションを新規作成</p></figcaption></figure>

### 2. 手数料率を選択

0.05% はステーブルコインペア、0.3% は一般的な資産、1% はマイナーな資産向けです。率が高いほど 1 回あたりの手数料収入は増えますが、約定回数は減る可能性があります。

### 3. 価格帯を設定

Min Price が最低価格、Max Price が最高価格、Current Price が現在の約定価格です。価格帯が狭いほど資金効率は高くなりますが、帯の外に出て手数料獲得が止まりやすくなります。

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>価格帯を設定</p></figcaption></figure>

### 4. 数量を入力して承認

あるトークンの流動性を初めて提供する場合は、先に承認が必要です。USDT の例では「Approve USDT」をクリックし、承認後に「Add」をクリックします。

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>承認して数量を入力</p></figcaption></figure>

### 5. 追加を確認

もう一度「Add」をクリックして確認し、取引のオンチェーン反映を待ちます。成功するとプールページにポジションが表示されます。

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>流動性の追加を確認</p></figcaption></figure>

### 6. ポジションの証明を確認

「In range」をクリックすると、そのポジションを表す NFT を確認できます。ペア、手数料率、ID、価格帯が表示されます。

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>V3 ポジション NFT</p></figcaption></figure>

### 7. 流動性を削除

プールページで「Remove Liquidity」をクリックし、撤去する数量を入力します。全額撤去する場合は `Max` を押してから「Remove」をクリックします。

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>流動性を削除</p></figcaption></figure>

もう一度確認し、オンチェーン反映を待ちます。撤去後もポジション NFT は残りますが、Uniswap 上では Inactive（非アクティブ）と表示されます。

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>削除を確認</p></figcaption></figure>

## 結果と注意点

* V3 のポジションは NFT で、ある価格帯におけるあなたの流動性を表します。撤去後も NFT は残る場合がありますが、状態は非アクティブになります。
* V3 は LP 配当や保有者配当などの複雑なコントラクトに対応しておらず、標準トークンのみが対象です。独自の仕組みを持つトークンは必ず V2 に追加してください。
* 価格が帯の外に出ると手数料獲得が止まり、片側の資産だけが残ることがあります。能動的に価格帯を調整する必要があります。
* V3 プールは V2 のように第三者のロックプラットフォームでロックしにくいため、長期の流動性コミットを行う前に確認してください。
* Arbitrum の Uniswap は V3 のみです。V2 の仕組みが必要な場合は SushiSwap V2 を使ってください。

## よくある質問

### Q: V3 と V2 はどう選びますか？

**A:** 標準トークンで資金効率を高めたい場合は V3、配当や送金税などの仕組みを持つトークンは V2 です。

### Q: 価格帯は狭いほうがよいですか？

**A:** 狭いほど資金効率は高くなりますが、価格が帯の外に出て手数料獲得が止まりやすくなります。自分の価格見通しに基づいて設定し、最高収益だけを見て決めないでください。

### Q: 撤去後になぜポジション NFT が残っていますか？

**A:** V3 のポジションは NFT です。流動性を撤去しても NFT は残る場合があり、Uniswap 上では非アクティブと表示され、手数料は発生しません。

### Q: V3 プールはロックできますか？

**A:** 第三者のロックプラットフォームによる V3 対応は限定的です。長期的なロックが必要な場合は、V2 でプールを作成してからロックツールを使ってください。

### Q: 配当付きトークンを V3 に追加できないのはなぜですか？

**A:** V3 は標準 ERC-20 のみに対応しています。配当や送金税などの仕組みは V3 プールで正常に動作しない可能性があり、取引が失敗することもあります。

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
