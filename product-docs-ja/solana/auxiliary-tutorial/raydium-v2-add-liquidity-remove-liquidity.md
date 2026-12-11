---
description: Raydium 旧版（V2 / AMM）公式画面で流動性を作成・削除する補足。GTokenTool の CreatePool を優先することを推奨します。
---

# Raydium V2 で流動性を作成 / 削除

このページでは、**Raydium 公式の旧版流動性画面**（一般に V2 / 標準 AMM と呼ばれ、OpenBook マーケットに依存）でプールを追加・撤去するおおよその流れを説明します。主に GTokenTool を使う場合は、プラットフォームのプール作成ページを直接使うことをおすすめします。費用と手順は現行の表示が基準です。

## 準備

1. Phantom などの Solana ウォレット。ネットワークはメインネット。
2. 対象トークンは通常、**凍結権限を放棄済み**である必要があります（放棄していないと、公式のプール作成で `freeze authority enabled` が発生する場合があります）。[トークン管理](https://sol.gtokentool.com/zh-CN/Token/management) で操作できます。
3. 公式旧版 V2 の経路を使う場合、通常は先に **OpenBook の Market ID** が必要です。GTokenTool では [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) で **AMM V4** を選ぶことを優先してください（流れの中でマーケットが自動作成され、「マーケット ID の作成 / 照会」ページを別途管理する必要はありません）。
4. 公式のプール作成費、マーケットレント、ネットワーク費を用意します（金額は Raydium / OpenBook の設定で変動し、各ページの表示が基準です）。

## 操作手順

### 推奨：GTokenTool のワンストップ作成

[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) を開き、**AMM V4**（または CPMM など）を選び、[流動性管理](../liquidity-management/) の該当チュートリアルに従って操作します。プラットフォームのサービス料は **0.08 SOL / プール** です。

### 公式 V2 画面でプール追加（補足）

1. Market ID を用意したうえで Raydium の流動性ページを開きます（公式ドメインと入口は変更される場合があるため、[raydium.io](https://raydium.io) の現在のナビゲーションを基準にしてください。旧ドキュメントでは `v2.raydium.io/pools` がよく使われました）。Market ID を保存し忘れた場合は、Solana エクスプローラーで作成時のハッシュを検索し、取引詳細から探せます。

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. ウォレットを接続 → プールを作成 → OpenBook マーケット ID を入力。

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. 両側の数量と開始時刻を設定 → 初期化を確認。通常、ウォレットで**複数回**の取引承認が必要です。署名漏れがあると失敗します。

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. AMM / プール ID を保存します。開始時刻前は、画面にポジションが表示されない場合があります。

### 公式画面で流動性を削除

1. Raydium の「Liquidity / Portfolio」で自分のポジションを探します。

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. 削除を選び、LP 数量または比率（MAX で全量）を入力 → ウォレットで確認。

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

GTokenTool の [流動性の削除](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)（サービス料 **0.005 SOL**）も使えます。

## 結果と注意点

* 公式 UI が一時的に固まるのはよくあることです。長時間応答がない場合は、更新、ノード変更、または GTokenTool への切り替えを試してください。
* Solana で「プールをロックする」場合、一般的には [LP のバーン](../liquidity-management/burn-liquidity.md) または [ロックの作成](../lock/create-lock.md) を使い、中央集権型のロックプラットフォームは使いません。

## よくある質問

### Q: base token freeze authority enabled と表示されます。

**A:** 先に凍結権限を放棄してからプールを作成してください。

### Q: base lot size is zero と表示されます。

**A:** 価格側の残高不足または数量が少なすぎます。基軸トークンの数量を増やしてください。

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
