---
description: SOL と WSOL を 1:1 で相互変換。ページ上は期間限定無料、アンラップは全額のみ対応。
---

# WSOL 交換

GTokenTool の **WSOL 交換**ツールは、ネイティブ SOL と Wrapped SOL（WSOL）を相互変換します。比率は **1 SOL = 1 WSOL** で、AMM を経由せずスリッページもありません。WSOL を使って DeFi、マーケットメイク、一括取引を行う場面に向いています。

ページ上の費用は**期間限定無料**（サービス料なし）と表示されています。初めて SOL を WSOL にラップするときは WSOL トークンアカウントが自動作成され、約 **0.00204 SOL** のレントがロックされます。アンラップしてアカウントを閉じると返金されます。仕組み上の制約により、**WSOL → SOL は全額交換のみ**です。

## 準備

1. Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. ラップ時は十分な SOL（ラップする数量、レント、ネットワーク費）。アンラップ時はウォレットに WSOL が必要です。
3. ネットワークは **Solana Mainnet** を選択します。デモのスクリーンショットでは「Connect」と表示され接続されていない場合がありますが、実際は接続してメインネットを選んでください。

## 操作手順

### 1. WSOL 交換を開いてウォレットを接続

開きます：[https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

デフォルトの方向は **SOL → WSOL** です。

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="WSOL ラップフォーム"><figcaption><p>ラップ方向：上に SOL、下に WSOL</p></figcaption></figure>

### 2. 数量を入力してラップを確認

金額を入力するか、**25% / 50% / 75% / MAX** を使います。レートが 1:1 であることを確認し、接続 / 確認をクリックしてウォレットで署名します。

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="ラップの確認"><figcaption><p>1 SOL = 1 WSOL。確認後に署名</p></figcaption></figure>

### 3. アンラップ（WSOL → SOL）に切り替え

中央の「交換」矢印をクリックし、WSOL → SOL に切り替えます。パーセントボタンは非表示になり、ページには常に「WSOL から SOL への交換は全額のみ」と表示されます。

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="WSOL アンラップ方向"><figcaption><p>WSOL → SOL に切り替え（全額のみ）</p></figcaption></figure>

{% hint style="warning" %}
アンラップは全額のみです。一部の WSOL だけを移したい場合は、他のツールで処理するか、必要な分だけラップしてください。
{% endhint %}

### 4. アンラップを確認

確認して署名します。アンラップに成功し WSOL アカウントが閉じられると、それまでロックされていたレントが返金されます。

## 結果と注意点

* ウォレットの SOL/WSOL 残高が想定どおり変化し、[Solscan](https://solscan.io) で確認できます。
* 費用はページの「期間限定無料」が基準です。ネットワーク費はオンチェーンで別途かかります。
* 初回ラップ時の約 0.00204 SOL のレントは、WSOL アカウントを閉じる（全額アンラップ）と返金されます。

## よくある質問

### Q: スリッページはありますか？

**A:** ありません。AMM を経由しない 1:1 のラップ / アンラップです。

### Q: アンラップで一部だけ交換できないのはなぜですか？

**A:** WSOL アカウントの仕組みによるもので、ページは全額交換を要求します。

### Q: ラップ時に SOL が少し減るのはなぜですか？

**A:** ラップ数量のほかに、初回の WSOL アカウント作成で約 0.00204 SOL のレントがかかり、ネットワーク費も加わります。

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
