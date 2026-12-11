---
description: Raydium / PumpSwap / Meteora などの直結プールから流動性を撤去します。サービス料 0.005 SOL / 回。
---

# Solana 流動性の削除

GTokenTool の**流動性削除**ツールは、「トークンコントラクト + 基軸トークン + プール種別」で自分の直結ポジションを探し、署名後に該当する SOL とトークンをウォレットへ戻します。

プラットフォームのサービス料は **0.005 SOL / 回**（ページ表示：`費用 0.005 SOL`）。ネットワーク費は別途です。

対応：**Raydium AMM V4、CPMM、CLMM、PumpSwap、Meteora DAMM V2**。

## 準備

1. そのポジションを保有する Solana ウォレット（[Phantom のインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。ネットワークは **Solana Mainnet**。
2. **0.005 SOL** + ネットワーク費を用意。
3. 追加時に使ったプール種別と基軸トークン（SOL / USDT / USDC）。

## 操作手順

### 1. 流動性削除ページを開いてウォレットを接続

開きます：[https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="流動性削除の空フォーム"><figcaption><p>Solana 流動性の削除（未接続 / 費用 0.005 SOL）</p></figcaption></figure>

### 2. トークン、基軸トークン、プール種別を入力

追加時と一致する **V4 / CP / CL / PS / D2** を選び、トークンコントラクトと基軸トークンを入力します。ツールは種別が一致する直結プールのみ認識します。

### 3. ポジションを確認して削除数量を設定

プール ID、LP 総量、あなたの LP 残高が表示されたら、以下を設定します。

* AMM / CPMM / PumpSwap：**LP 数量**で撤去し、25/50/75/100% のショートカットが使えます。
* CLMM / DAMM V2：**0〜100%** の比率で撤去し、100% で position NFT が閉じられます。

### 4. 署名して確認

費用 **0.005 SOL** を確認して署名します。撤去した資産は現在接続中のウォレットへ戻ります。ページは正確な着金額を事前に示さず、オンチェーンの精算を基準とします。

## 結果と注意点

* ポジションが見つからない場合、多くは基軸トークンやプール種別の選択ミス、またはポジションが別の DEX にあります。
* プール撤去を永久に放棄する場合は [流動性のバーン](burn-liquidity.md) を使ってください。
* PumpSwap で複数ポジションがある場合は [一括削除](batch-remove-liquidity.md) を使えます。

## よくある質問

### Q: 撤去前に受け取れる数量は分かりますか？

**A:** ページはプールと LP 情報を表示します。実際の数量は約定時のプール内比率で精算されます。

### Q: 0.005 SOL のほかに何を支払いますか？

**A:** Solana のネットワーク費と優先費を、接続中のウォレットが支払います。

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
