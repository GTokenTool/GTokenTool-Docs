---
description: 現在のウォレットのトークンアカウントを閉じてレントを回収。サービス料は回収額の 5%。
---

# Solana レント回収

Solana では、各トークンアカウントが約 **0.00204 SOL** のレントをロックします。GTokenTool の**レント回収**ツールは、空または不要になったトークンアカウントをスキャンして閉じ、レントをウォレットへ戻します。Token-2022 に対応します。ページには「現在のウォレット」と「ウォレットの一括インポート」の 2 つのモードがあり、一括の使い方は [レントの一括回収](rent-bulk-withdrawal.md) を参照してください。

サービス料は回収額の **5%**（1 アカウントあたり約 **0.0001 SOL**）。回収するにはウォレット残高が **0.001 SOL** より大きい必要があります（ネットワーク費の支払い用）。

## 動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## 準備

1. Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 過去にトークンを受け取り、空または閉鎖可能なアカウントがあるウォレット。
3. ウォレットにネットワーク費を支払う約 **0.001 SOL** 以上。
4. ネットワークは **Solana Mainnet** を選択します。デモのスクリーンショットでは「Connect」と表示され接続されていない場合がありますが、実際は接続してメインネットを選んでください。

## 操作手順

### 1. レント回収を開いてウォレットを接続

開きます：[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

**Solana Mainnet** を選択し、「Connect」をクリックします。デフォルトは「現在のウォレット」タブです。

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="レント回収：現在のウォレット"><figcaption><p>アカウントを閉じて Solana を回収（現在のウォレット）</p></figcaption></figure>

### 2. 安全上の注意を読み、アカウントを絞り込む

必ず先に「安全上の注意、まず一度お読みください」を開いてください。

1. 空アカウントの回収は通常影響なく、対応するレントを安心して受け取れます。
2. **空でないアカウント**の回収は、先に Token または NFT をバーンしてから閉じるため、価値がないことを確認してください。
3. 回収額はアカウントを閉じること自体から生まれ、アカウント内のトークン数とは無関係です（1 個でも 10 万個でもレントは同じ）。
4. 推定額と実際は多少異なる場合があり、約定結果を基準にしてください。

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="安全上の注意"><figcaption><p>安全上の注意のダイアログ</p></figcaption></figure>

「すべて / 空のアカウント」で絞り込み、「すべて選択」または個別にチェックできます。「空アカウントを回収」をオンにすると、空のアカウントも同時に閉じます。

### 3. 確認して署名し回収

「推定回収額」と閉じるアカウント数を確認し、ページのボタンで回収を開始してウォレットで確認します。費用行に今回のサービス料が 5% と表示されます。

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="トークン一覧と空アカウントの回収"><figcaption><p>トークン一覧と「空アカウントを回収」スイッチ</p></figcaption></figure>

{% hint style="danger" %}
空でないアカウントは、バーンすると取り消せません。一覧にまだ価値のあるトークンや NFT がないか再確認してください。
{% endhint %}

### 4. 複数の秘密鍵を一括処理する場合

「ウォレットの一括インポート」タブに切り替えます（URL は `rentRecovery?mode=batch` になります）。流れは一括のチュートリアルを参照してください。[一括入口](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery) から入ることもできます（同じページの一括モードへ遷移します）。

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="ウォレットの一括インポートタブ"><figcaption><p>同じページの「ウォレットの一括インポート」モード</p></figcaption></figure>

## 結果と注意点

* 回収成功の通知が出てウォレットの SOL が増え、[Solscan](https://solscan.io) で取引を確認できれば成功です。
* 閉じたアカウントごとに約 **0.00204 SOL** が返り、その約 5% がサービス料です。
* USDC などのルールは一括モードのページ表示が基準です。現在のウォレットモードでは一覧で選択できるアカウントを基準にしてください。

## よくある質問

### Q: Solana のアカウントレントとは何ですか？

**A:** 各トークンアカウントが存続するために一定の SOL をロックする必要があり、アカウントを閉じるとそのレントが返金されます。

### Q: 空のアカウントと空でないアカウントの違いは？

**A:** 空のアカウントは残高が 0 で、閉じればレントを回収できます。空でないアカウントは残高を先に破棄してから閉じるため、不可逆です。

### Q: 残高不足と表示されるのはなぜですか？

**A:** ネットワーク費を支払うため、ウォレットに約 0.001 SOL 以上が必要です。少量の SOL を入れてから再試行してください。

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
