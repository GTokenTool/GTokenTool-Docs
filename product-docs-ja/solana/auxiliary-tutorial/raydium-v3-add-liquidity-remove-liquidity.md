---
description: Raydium の標準 / CPMM などの公式画面でプールを追加・撤去する補足。GTokenTool の CreatePool と比較します。
---

# Raydium V3 で流動性を追加 / 削除

コミュニティのドキュメントで「Raydium V3」は、**OpenBook を自前で作成せず、費用がより低い標準プール（CPMM など）**の経路を指すことが多いです。具体的なボタン文言は Raydium 公式サイトの現在の UI を基準にしてください。GTokenTool では CreatePool の **CPMM**（および CLMM など）が対応します。

## 動画チュートリアル

{% embed url="https://youtu.be/AEkgk44asBI" %}

## 準備

1. Solana ウォレット。トークンは Raydium の要件に従って凍結 / ミント権限を処理します（多くの場合、凍結権限の放棄が必要）。
2. プール作成費（公式 CPMM では約 **0.2 SOL** 程度が一般的）とネットワーク費を用意。GTokenTool は別途プラットフォーム料 **0.08 SOL / プール** を徴収します。
3. 一部の第三者スナイプ / ダッシュボードツールは CPMM / CLMM への対応が不完全であることを理解しておきます。

## 操作手順

### 推奨：GTokenTool

1. [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) を開きます。
2. **CPMM**（標準の定積）または **CLMM** を選択。
3. トークンペアと数量 / 価格を入力 → 署名。詳細は [Raydium CPMM 教程](../liquidity-management/raydium-cpmm-create-liquidity.md)、[CLMM 教程](../liquidity-management/raydium-clmm-create-liquidity.md) を参照してください。

### 公式画面でプール追加（補足）

1. [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/)（または公式ナビの流動性入口）を開き、ウォレットを接続します。右上の設定から言語を切り替えられます。

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. 作成 → 標準 AMM / CPMM を選択（集中流動性は CLMM を選び、操作はより複雑です）。

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. トークン数量、価格側数量、開始時刻、初期価格を入力 → 初期化してウォレットで確認。

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

開始時刻について、Raydium は通常 UTC とローカルタイムゾーンの対応を表示します。

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. 成功通知に表示されるプール情報を保存します。

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### 流動性の削除

* 公式：Portfolio / マイポジションで標準プールを探し、比率どおりに削除します。

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* または GTokenTool の [流動性の削除](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) を使います。

将来の開始時刻を設定した場合、開始前はポジションが見えないことがあります。

## よくある質問

### Q: V3 / CPMM は旧 V2 より何が優れていますか？

**A:** 通常、Market ID を手動作成する必要がなく、プール作成コストが低く、Token-2022 にも対応しやすいです。欠点は、一部の旧ツールチェーンが未対応の場合があることです。

### Q: 凍結権限を閉じていません。

**A:** [トークン管理](https://sol.gtokentool.com/zh-CN/Token/management) で凍結を放棄してから再試行してください。それでも失敗する場合はキャッシュを消すか、ネットワークを変えて再試行します。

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
