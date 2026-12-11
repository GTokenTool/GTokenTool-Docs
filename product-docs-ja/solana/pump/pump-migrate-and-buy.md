---
description: pump.fun のボンディングカーブで先に購入し、PumpSwap へ移行した後、同じ Jito Bundle で新しいプールから購入を続けます。
---

# Pump 移行と購入

「Pump 移行と購入」は、完了した pump.fun のボンディングカーブで先に購入し、PumpSwap への移行を実行したうえで、同じ Jito Bundle 内で新しいプールから購入を続けます。内盤と外盤は 2 つのウォレット表に分かれています。黄色い案内にアドレス上限と支払者が書かれています。未接続時の主操作は **Connect** で、「シミュレーション結果」「バンドル購入」ボタンは表示されません（これらの文言は黄色帯とガイドにあります）。ページ下部の費用は **0.005 SOL**（単価）。ガイドには、サービス料は全ウォレット数で計算し、最初の外盤ウォレットが一括で支払うとあります。空のフォームに DEX / PumpFun セレクターはありません。

## 準備

1. パソコンまたはスマートフォン、および Solana ウォレットのインストール（[Phantom ウォレットのインストール](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. すでにボンディングカーブ上にあり、移行準備ができているトークンのコントラクトアドレス。
3. 内盤と外盤の購入ウォレット、およびそれぞれの購入金額。最初の外盤ウォレットは Jito チップとサービス料を支払い、移行を署名して実行できる必要があります。
4. **費用と上限**：
   * 黄色帯の原文：内盤は最大 **12** ウォレット。外盤の上限は内盤数に応じて減り、内盤 1–4 / 5–8 / 9–12 個のときそれぞれ **6 / 4 / 2** 個です。Jito チップと **0.005 SOL / ウォレット**のサービス料は**最初の外盤ウォレット**が支払います。各ウォレットには購入金額とネットワーク費も必要です。
   * ガイド原文：サービス料は **0.005 SOL × 全ウォレット数（内盤 + 外盤、VIP 0.001）** で、最初の外盤ウォレットが移行取引の中で一括で支払います。ページ下部の Fee は単価です。
   * チップの段階は **0.0001 / 0.0003 / 0.0008** SOL。

## 操作手順

### 1. Pump 移行と購入ページを開く

開きます：[https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

ページタイトルは「Pump 移行と購入」です。未接続時は **Connect** が表示されます。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="移行と購入の未接続ページ全体"><figcaption><p>未接続のページ全体：購入トークン、内盤/外盤ウォレット、加速チップ、黄色帯の説明。主操作は Connect</p></figcaption></figure>

### 2. 購入トークンを入力

「01 購入トークン」にトークンアドレスを入力します。このページの空フォームに DEX / PumpFun セレクターはありません（Pump 向けのツールです）。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="購入トークンの空入力"><figcaption><p>移行して購入するトークンを入力。DEX のドロップダウンはありません</p></figcaption></figure>

### 3. 内盤購入ウォレットを設定

「02 内盤購入ウォレット設定」で「ウォレットをインポート」をクリックし、購入数量を入力します。空状態：「まだウォレットがありません。『ウォレットをインポート』から追加してください」。更新、すべて削除、送金、回収も使えます。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="内盤購入ウォレットの空表"><figcaption><p>内盤ウォレット一覧が空のときはインポートして購入数量を入力。上限は黄色帯を参照</p></figcaption></figure>

### 4. 外盤購入ウォレットを設定

「03 外盤購入ウォレット設定」でも同様にウォレットをインポートし、購入数量を入力します。最初の外盤ウォレットがサービス料と Jito チップを支払い、移行を署名して実行します。

{% hint style="warning" %}
最初の外盤ウォレットに十分な SOL があることを確認してください。秘密鍵は公式ページでのみインポートし、他人へ送らないでください。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="外盤購入ウォレットの空表"><figcaption><p>外盤ウォレット一覧。最初の外盤ウォレットがサービス料・チップを負担し、移行を実行</p></figcaption></figure>

### 5. 黄色帯を読み、チップを設定

「04 加速チップ」で段階を選択します。黄色い説明（原文の要点）を最後まで読んでください。内盤購入、移行、外盤購入は同じ Jito Bundle に署名され、この順に実行され、全体が一緒にオンチェーンされるか一緒に失敗します。内盤は最大 12。外盤は内盤数に応じて 6/4/2。Jito チップと 0.005 SOL/ウォレットのサービス料は最初の外盤ウォレットが支払います。「シミュレーション結果」はバンドル全体のシミュレーションのみで、取引はブロードキャストしません。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="加速チップと黄色の説明"><figcaption><p>チップの段階と、黄色帯のアドレス上限・支払者の説明</p></figcaption></figure>

### 6. 接続後にシミュレーションとバンドル購入

未接続時のフォームの主操作は未クリックの **Connect** で、「シミュレーション結果」や「バンドル購入」は表示されません。ガイドの「やり方」には、まず「シミュレーション結果」をクリックして mainnet でバンドル全体をシミュレーションし（ブロードキャストなし）、問題がなければ「バンドル購入」をクリックするとあります。ウォレット接続後は、画面に実際に表示されるボタンに従って操作し、ウォレットで確認してください。下部の費用は **0.005 SOL**（単価）です。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="未接続時の Connect と費用"><figcaption><p>未接続時は Connect と費用 0.005 SOL のみ。シミュレーション / バンドル購入ボタンは接続後の画面表示に従って操作</p></figcaption></figure>

## 結果と注意点

* 内盤購入 → 移行 → 外盤購入が同じ Bundle で、全成功か全失敗です。
* アドレス上限と支払者は黄色帯を基準にしてください。下部の Fee は単価で、総額はガイドの式で見積もります。
* 未接続時は「シミュレーション結果」「バンドル購入」ボタンが表示されません。
* このチュートリアルでは署名済み・送信済みの結果は掲載していません。

## よくある質問

### Q: 内盤と外盤は最大いくつのウォレットですか？

**A:** 黄色帯：内盤は最大 12。外盤は内盤 1–4 / 5–8 / 9–12 のときそれぞれ 6 / 4 / 2 です。

### Q: サービス料は誰が支払い、どう計算されますか？

**A:** 黄色帯：Jito チップと 0.005 SOL/ウォレットのサービス料は最初の外盤ウォレットが支払います。ガイド：0.005 SOL × 全ウォレット数（内盤 + 外盤、VIP 0.001）を移行取引で一括で支払います。下部の Fee は単価です。

### Q: 「シミュレーション結果」が表示されないのはなぜですか？

**A:** ウォレット未接続時はフォームに Connect だけが表示されます。シミュレーションとバンドル購入の文言は黄色帯 / ガイドにあり、接続後にページの実際のボタンで操作します。

### Q: DEX の選択はありますか？

**A:** 空のフォームに DEX / PumpFun セレクターはありません。

## GTokenTool へのリンク <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
