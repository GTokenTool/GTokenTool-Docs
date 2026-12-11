---
description: Meteora 公式画面または GTokenTool で DLMM / DAMM 流動性を作成・撤去する補助チュートリアル。
---

# Meteora swap でプール追加 / 撤去

Meteora は Solana の流動性インフラ（動的プール、DLMM など）を提供します。プールを作成すると、トークンが Jupiter などのアグリゲーターにルーティングされる可能性があります（表示されるかは Jupiter のルールとプールの品質によります）。

## 準備

1. Solana ウォレットと、十分な対象トークン・基軸トークン（SOL/USDC など）。
2. アグリゲーターに収録されやすくするには、相手側の流動性規模などの要件を満たす必要があります（Jupiter のドキュメントを基準）。
3. GTokenTool の CreatePool で **DLMM** または **DAMM V2** を直接選ぶこともできます。

## 操作手順

### 推奨：GTokenTool

[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) を開き、**DLMM** または **DAMM V2** を選び、該当チュートリアルに従って入力します。プラットフォーム料は **0.08 SOL / プール** です。

### 公式画面（補足）

1. Meteora アプリを開きます：[https://app.meteora.ag](https://app.meteora.ag)（プール種別の入口は公式ナビを基準）。Create Pool / プール作成を探します。

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Create Pool / プール作成を選び、プロジェクトに応じてプール種別（変動プール / ステーブルプールなど。一部の meme オプションは流動性を永久ロックする場合があるため、説明をよく読んでください）を選択します。

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Base（自分のトークン）と Quote（SOL/USDC など）を選び、初期数量を入力して価格を決めます。

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. ウォレットで確認するとプールページへ進み、Deposit / Withdraw / Swap で管理できます。

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### プールの撤去

公式プールページで **Withdraw** を選ぶか、GTokenTool の [流動性の削除](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)（DAMM V2 などはプール種別を正しく選択）を使います。

## よくある質問

### Q: 流動性 500 ドル以上が必須ですか？

**A:** これは旧ドキュメントの「Jupiter に載りやすくする」ための経験的な目安で、オンチェーンでプール作成に必須の条件ではありません。Jupiter の最新の上場 / ルーティング要件を基準にしてください。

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
