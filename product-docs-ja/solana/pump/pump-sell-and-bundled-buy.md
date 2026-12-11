---
description: 1 つのウォレットで売却し、複数のウォレットで同じ Jito Bundle 内に購入します。
---

# Pump 売却とバンドル購入

「売却して再購入」は、1 つのウォレットでトークンを売却し、複数の別ウォレットで同じ Jito Bundle 内に購入します。売却と購入は同一ブロックで完了します。各購入ウォレットは自分の資金と数量を使います。ページの費用表示は **0.005 SOL**。フォームの費用説明には、サービス料はチェックした購入ウォレットごとに **0.005 SOL**（メンバー 0.001 SOL）で**売却ウォレット**が一括で支払い、チップは 1 ラウンドにつき 1 回だけ売却ウォレットが支払うとあります。空のフォームに DEX のドロップダウンはありません。

## 準備

1. パソコンまたはスマートフォン、および Solana ウォレットのインストール（[Phantom ウォレットのインストール](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. トークンのコントラクトアドレス、そのトークンを保有する売却ウォレット 1 つ、SOL を持つ購入ウォレット 1 つ以上。
3. 売却ウォレットには、サービス料合計、今回のチップ、ネットワーク費を残します。
4. **費用**：下部「費用 0.005 SOL」。フォーム原文：サービス料はチェックした購入ウォレットごとに 0.005 SOL（メンバー 0.001 SOL）で、合計は売却ウォレットが一括で支払います。チップは 1 ラウンド 1 回だけ売却ウォレットが支払い、購入ウォレットの数とは無関係です。ネットワーク費は取引ごとに個別に差し引かれます。ガイドには、サービス料 0.005 SOL × 購入アドレス数（VIP 0.001）を売却ウォレットが一括で支払うともあります。チップの段階は **0.0001 / 0.0003 / 0.0008** SOL。

## 操作手順

### 1. 売却して再購入ページを開く

開きます：[https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

ページタイトルは「売却して再購入」です。未接続時の主操作は **Connect** です。空のフォームに DEX セレクターはありません。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="売却して再購入の未接続ページ全体"><figcaption><p>未接続のページ全体：トークンアドレス、売却ウォレット、購入ウォレット、加速チップ。主操作は Connect</p></figcaption></figure>

### 2. トークンアドレスを入力

「01 トークンアドレス」で「トークンアドレスを選択または入力」に従って入力します。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="トークンアドレスの空入力"><figcaption><p>売却して再購入するトークンアドレスを入力</p></figcaption></figure>

### 3. 任意：指定アドレスへ購入

必要に応じて「トークンを指定アドレスへ購入（任意）」を開くか入力します。未入力なら、ページのデフォルトのロジックで各購入ウォレットへ購入します。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="指定アドレスへの購入は任意"><figcaption><p>任意の「トークンを指定アドレスへ購入（任意）」</p></figcaption></figure>

### 4. 売却ウォレットを設定

「売却ウォレット設定」で売却ウォレットの「秘密鍵」を入力し、「売却数量 / TOKEN」（MAX 可）を入力します。空状態ではウォレットアドレスと残高が空です。

{% hint style="warning" %}
秘密鍵は公式ページでのみ入力してください。売却ウォレットは今回のサービス料とチップも支払うため、十分な SOL を残してください。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="売却ウォレットの空表"><figcaption><p>売却ウォレットの秘密鍵と売却数量。未入力時は残高が空</p></figcaption></figure>

### 5. 購入ウォレットをインポート

「02 購入ウォレット設定」で「ウォレットをインポート」をクリックします。「ウォレットを更新」「すべて削除」「送金」「回収」も使えます。空状態：「まだウォレットがありません。『ウォレットをインポート』から追加してください」。表にはチェック、アドレス、SOL 残高、購入数量などの列があります。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="購入ウォレットの空一覧"><figcaption><p>購入ウォレット一覧が空のときは「ウォレットをインポート」で追加し、購入数量を入力</p></figcaption></figure>

### 6. 費用と加速チップを確認

フォームの費用説明（原文）：

* サービス料：チェックした購入ウォレットごとに 0.005 SOL（メンバー 0.001 SOL）。合計は売却ウォレットが一括で支払います。
* チップ：1 ラウンド 1 回だけ売却ウォレットが支払い、チェックした購入ウォレット数とは無関係です。
* ネットワーク費：取引ごとに個別に差し引かれ、その取引を送ったウォレットから引かれます。

「03 加速チップ」で段階またはカスタムを選びます。未接続時の主操作は **Connect**、下部の費用は **0.005 SOL** です。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="費用説明と加速チップ"><figcaption><p>サービス料とチップの説明を確認し、加速チップを選択。未接続時は Connect、費用 0.005 SOL</p></figcaption></figure>

## 結果と注意点

* 売却と購入は同じ Jito Bundle で送信され、全体が成功するか全体が失敗します。
* サービス料は**チェックした購入ウォレット**ごとに計算され、売却ウォレットが支払います。売却ウォレットの SOL が十分か確認してください。
* 空のフォームに DEX のドロップダウンはありません。
* このチュートリアルでは署名済み・送信済みの結果は掲載していません。

## よくある質問

### Q: サービス料は誰を基準に計算し、誰が支払いますか？

**A:** チェックした購入ウォレットごとに 0.005 SOL（メンバー 0.001）で、売却ウォレットが一括で支払います。チップは 1 ラウンド 1 回で、これも売却ウォレットが支払います。ガイドには「0.005 SOL × 購入アドレス数（VIP 0.001）を売却ウォレットが一括で支払う」とあります。

### Q: 空のフォームに DEX のドロップダウンはありますか？

**A:** ありません。

### Q: 「トークンを指定アドレスへ購入」は必須ですか？

**A:** いいえ。任意と明記されています。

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
