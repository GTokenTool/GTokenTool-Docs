---
description: Orca 公式画面または GTokenTool で流動性を作成 / 撤去する補足説明。
---

# Orca で流動性を作成 / 撤去（プール追加）

Orca は Solana の主要 DEX の 1 つです。Orca 公式 UI でプールを追加することも、GTokenTool の [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) で **Orca** を選ぶこともできます。

## 準備

1. Solana ウォレット。プラットフォーム料（GTokenTool **0.08 SOL / プール**）と Orca 側のアカウント / ネットワーク費を用意。
2. 対象トークンと基軸トークンの残高。ステーブルプール / 集中流動性のパラメータの意味を理解しておきます。

## 操作手順

### 推奨：GTokenTool

1. [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) を開きます。
2. **Orca** を選択。
3. ページに従って初期価格と預入数量を入力 → 署名。詳細は [Orca でプールを作成](../liquidity-management/orca-create-stable-liquidity.md) を参照してください。

### 公式画面（補足）

1. [https://www.orca.so](https://www.orca.so) の流動性 / プール入口（旧ドキュメントでは `orca.so/create-pool` がよく使われました）を開き、ウォレットを接続します。トークン情報を入力します。

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. トークンペアとプール種別を選び、数量または価格帯を入力します。

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. 取引を確認し、ポジション情報を保存します。Liquidity / Portfolio で確認できます。

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. 撤去時はポジションページで流動性を減らすかポジションを閉じ、ウォレットでの確認を基準にします。

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## よくある質問

### Q: Raydium のプールと共用できますか？

**A:** できません。DEX ごとにポジションは通用せず、削除時は正しいプラットフォームを選ぶ必要があります。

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
