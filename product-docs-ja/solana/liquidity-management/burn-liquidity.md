---
description: Raydium / PumpSwap / Meteora などの LP やポジション NFT をバーンし、プール撤去の権利を永久に放棄します。サービス料 0.01 SOL。
---

# Solana 流動性プールのバーン

GTokenTool の**流動性バーン**ツールは、対応プールの LP トークンまたはポジション NFT をバーンし、対応する流動性の権利を永久に削除します。プールの準備高は取引用にプール内へ残りますが、バーンしたシェアは後から撤去できなくなります。

プラットフォームのサービス料は **0.01 SOL**（ページ表示：`費用 0.01 SOL`）。別途 Solana ネットワーク費がかかります。

対応プール種別：**Raydium AMM V4、CPMM、CLMM、PumpSwap、Meteora DAMM V2**。

## 準備

1. Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）で、バーンする LP / ポジションを保有していること。
2. **0.01 SOL** のサービス料 + ネットワーク費を用意。
3. 追加時に使った**プール種別**と**基軸トークン**（SOL / USDT / USDC）を確認。
4. プール撤去の権利を本当に永久放棄するか確認してください。操作は取り消せません。

## 操作手順

### 1. 流動性バーンページを開いてウォレットを接続

開きます：[https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

中国語と **Solana Mainnet** を確認し、「Connect」をクリックします。

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="流動性バーンの空フォーム"><figcaption><p>流動性バーン（未接続 / 費用 0.01 SOL）</p></figcaption></figure>

### 2. トークンを入力し、基軸トークンとプール種別を選択

* **トークンコントラクト**を入力します（LP やプールアドレスも入力可。ページは自動識別に対応）。
* 基軸トークン（SOL / USDT / USDC）を選択。
* プール種別（**V4 / CP / CL / PS / D2**）を選択。追加時と一致させる必要があります。

### 3. ポジションの詳細を確認

一致するとプール ID、LP 関連情報、あなたの残高が表示されます。ポジションがない場合は、種別や基軸トークンの選択ミスを確認してください。

### 4. バーン数量を設定して確認

* AMM V4 / CPMM / PumpSwap：残高を超えない LP 数量を入力するか、**25% / 50% / 75% / 100%** のショートカットを使えます。
* CLMM / DAMM V2：ポジションは NFT で、**全量**バーンとなり、部分数量の入力欄はありません。

費用 **0.01 SOL** を確認して送信し、ウォレットで署名します。

{% hint style="danger" %}
バーンは取り消せません。LP が破棄されるかポジション NFT がバーン先へ送られると、対応する流動性は取り戻せず、手数料収益も得られなくなります。
{% endhint %}

## 結果と注意点

* バーン ≠ 撤去：準備高はプールに残り、市場の価格曲線は変わりません。失われるのはあなたの LP 権利です。
* トークンを取り戻したいだけなら [流動性の削除](remove-liquidity.md) を使い、バーンしないでください。

## よくある質問

### Q: バーンと削除の違いは？

**A:** 削除は SOL / トークンを比率どおりウォレットへ戻します。バーンは LP 権利を破棄し、元本は戻りません。流動性を「撤去できない」ことの証明に使います。

### Q: 一部だけバーンできますか？

**A:** 代替可能な LP プールでは可能です。CLMM / DAMM V2 は全量のみです。

### Q: 費用はいくらですか？

**A:** 1 回 **0.01 SOL** のサービス料 + ネットワーク費です。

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
