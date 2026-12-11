---
description: 1 つのアドレスから複数の受取人へ NFT を一括送信。CSV インポートに対応し、1 回の取引で複数の送信をまとめてガス代を節約できます。
---

# NFT の一括送信

**GTokenTool** の **NFT 一括送信ツール**は、NFT の大量送信という手間を解決する効率的なオンチェーン配布ツールです。**複数アドレスの一括インポート、自動バッチ実行、送信状態のリアルタイム追跡**に対応します。ガス代と作業時間を大幅に節約し、資産を正確に届ける点が特長です。NFT のエアドロップ施策やコミュニティ報酬を行う **NFT プロジェクト、デジタルアーティスト、コミュニティ運営者**に向いており、ユーザーとの交流やブランド認知の効率を高めます。

## 準備

* ウォレットを接続してネットワークを確認し、ガス代を支払うネイティブトークンを用意します。
* NFT のコントラクトアドレスを用意します。
* 受取アドレスと tokenId を 1 行 1 件で整理します。
* 現在のウォレットがこれらの NFT を保有していることを確認します。

## 操作手順

### 1. ウォレットを接続して NFT コントラクトを入力

[NFT 一括送信](https://gtokentool.com/sendernft?chainId=56) を開き、ウォレットを接続し、送信する ERC-721 コントラクトアドレスを入力します。

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>NFT コントラクトアドレスを入力</p></figcaption></figure>

### 2. 承認して受取アドレスを入力

まずこの NFT コントラクトの送信権限を一括ツールのコントラクトに承認し（1 回のみ）、「受取アドレス,TokenID」を 1 行ずつ入力します。1 バッチ最大 200 件です。

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>受取アドレスと TokenID を入力</p></figcaption></figure>

### 3. 確認して送信

サービス料を確認して送信をクリックし、ウォレットで取引を確認します。

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>確認して送信</p></figcaption></figure>

## 結果と注意点

* NFT の一括送信にプラットフォーム手数料はなく、ガス代のみです。
* 各 tokenId は 1 回だけ送信できます。アドレスと tokenId の数は一致させてください。
* 送信前に少額・少件で試し、コントラクトと tokenId が正しいことを確認してください。

## よくある質問

### Q: 手数料はどう計算されますか？

**A:** 無料で利用でき、ガス代のみ支払います。

### Q: 誤って送った場合に取り消せますか？

**A:** オンチェーン取引は取り消せません。確認してから送信してください。

### Q: 送信に失敗した NFT は返金されますか？

**A:** 失敗した NFT は元のウォレットへ自動で戻ります。

### GTokenTool へのリンク <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
