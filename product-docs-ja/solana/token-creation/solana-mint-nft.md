---
description: 画面の順番に沿って Solana で NFT を作成：ウォレット接続、画像アップロード、情報入力、権限設定、確認。
hidden: true
---

# Solana で NFT を作成する方法

このページでは作成画面の順番に沿って、GTokenTool で Solana 上に NFT を作る手順を説明します。ウォレット接続、NFT モードの選択、画像アップロード、情報入力、権限設定、最後に作成確認です。各ステップに画面のスクリーンショットを添えており、初めて操作する方でも照らし合わせて進められます。

ここで紹介する内容は [Solana NFT の作成](mint-nft.md) と同じ機能で、そちらには動画もあります。

## 準備

1. Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. プラットフォームのサービス料は 0.05 SOL です。アカウントのレント、ネットワーク費などの諸費用を含めると、実際には 0.05 SOL より多く必要になります。具体的な金額は送信前にページに表示されます。
3. ネットワークが安定するよう VPN / 加速サービスを用意してください。
4. NFT 画像（ロゴとしてアップロード）と関連情報。
5. スマートフォンで操作する場合は Phantom または OKX Web3 ウォレットを使ってください。TP ウォレットはロゴをアップロードできないため使用しないでください。

## 操作手順

### 1. Phantom ウォレットを接続

発行ページを開きます：[https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)。「ウォレットを接続」をクリックし、ネットワークノードで **Main**（メインネット）を選択します。下図はテストネットでの例です。実際の作成では Main を選んでください。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>ウォレット接続をクリックしてネットワークを選択</p></figcaption></figure>

「ウォレットを接続」をクリックするとウォレット選択ウィンドウが表示されるので、Phantom を選び、ウォレットで接続を確認します。ウォレットには 0.05 SOL のサービス料と、アカウントレント・ネットワーク費などの諸費用を支払える SOL が必要です。具体的な金額は送信前にページに表示されます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Phantom ウォレットを選択</p></figcaption></figure>

接続に成功すると、右上にウォレットアドレスが表示されます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>右上にウォレットアドレスを表示</p></figcaption></figure>

### 2. NFT モードを選択

「トークンモード」のドロップダウンで「NFT」を選びます。ページが NFT 用の入力項目に切り替わります。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>NFT モードを選択</p></figcaption></figure>

### 3. NFT 画像をアップロード

ロゴ領域をクリックし、NFT にする画像を選択します。推奨サイズは 1000×1000 ピクセルで、png、jpg、gif に対応します。アップロードできない場合はネットワークを切り替えて再試行してください。成功すると画像とファイル名がアップロード領域に表示されます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>NFT 画像をアップロード</p></figcaption></figure>

### 4. NFT 情報を入力

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>NFT 情報を入力</p></figcaption></figure>

**NFT 名称**：NFT の名称。最大 32 文字。

**NFT シンボル**：NFT の略称。最大 10 文字。

**NFT 説明**：この NFT の紹介。

### 5. 任意項目を入力

以下はすべて任意です。不要な項目は空欄でかまいません。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>任意項目を入力</p></figcaption></figure>

**公式サイト**：プロジェクトの公式サイトリンク。

**Telegram**：Telegram リンク。

**X（Twitter）**：X のリンク。

**Discord**：Discord リンク。

**タグ**：最大 5 個まで。タグを入力して「追加」をクリックすると追加され、不要なタグは削除できます。

### 6. 詳細オプションを設定（任意）

「詳細オプション」をオンにすると、作成時に以下の権限を放棄するか決められます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>詳細オプション</p></figcaption></figure>

**更新権限を放棄**：放棄後は NFT のメタデータ（名称、シンボル、画像など）を変更できなくなります。

**凍結権限を放棄**：放棄後は保有者ウォレット内のトークンを凍結できなくなります。

### 7. 「確定」をクリックして作成完了

すべての情報を確認し、「確定」をクリックして、表示されるウォレットウィンドウで支払いを確認します。作成に成功すると「トークン作成成功」ウィンドウが表示され、トークンのコントラクトアドレスが表示されるので、クリックしてコピーできます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>作成成功。コントラクトアドレスを表示</p></figcaption></figure>

## 結果と注意点

* ダイアログに「トークン作成成功」とコントラクトアドレスが表示されれば、NFT は作成済みです。Solana のブロックエクスプローラー [https://solscan.io](https://solscan.io) でそのアドレスを検索して確認できます。
* 権限は放棄後に復元できません。作成前にしっかり検討してください。
* ウォレットに画像や名称がすぐ表示されないのは、ウォレット側の情報更新の遅延がよくある原因です。まずブロックエクスプローラーで確認してください。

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
