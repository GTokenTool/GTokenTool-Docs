---
description: Solana で NFT を作成：NFT モードを選び、画像をアップロードして名称と説明を入力し、権限を設定します。
---

# Solana NFT の作成

GTokenTool の NFT 作成機能は、Solana 上で NFT（非代替性トークン）をミントします。画像をアップロードし、名称、シンボル、説明を入力して確認すると、オンチェーンで唯一のデジタルコレクションが生成されます。Metaplex の公式標準に準拠しており、プロトコルの詳細やコードを知る必要はありません。

デジタルアーティストの作品公開、プロジェクトの NFT チケットや会員カード、一般ユーザーのオンチェーン記念品のミントに向いています。画面ごとのスクリーンショット付きの手順は [Solana で NFT を作成する方法](solana-mint-nft.md) を参照してください。

## 動画チュートリアル

{% embed url="https://youtu.be/Ld5lywJEUQw?si=qwP-sdUb3izH-Psy" %}

## 準備

1. Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. プラットフォームのサービス料は 0.05 SOL です。アカウントのレント、ネットワーク費などの諸費用を含めると、実際には 0.05 SOL より多く、約 0.07 SOL が必要になる場合があります。具体的な金額は送信前にページに表示されます。
3. ネットワークが安定するよう VPN / 加速サービスを用意してください。
4. NFT 画像（ロゴとしてアップロード）と関連情報。
5. スマートフォンで操作する場合は Phantom または OKX Web3 ウォレットを使ってください。TP ウォレットはロゴをアップロードできないため使用しないでください。

## 操作手順

### 1. Phantom ウォレットを接続

発行ページを開きます：[https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

「ウォレットを接続」をクリックし、ウォレットで接続を確認して、ネットワークノードで **Main**（メインネット）を選択します。下図はテストネットでの例です。実際の作成では Main を選んでください。

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>ウォレットを接続してメインネットを選択</p></figcaption></figure>

### 2. NFT モードを選び、NFT 情報を入力

「トークンモード」で「NFT」を選ぶと、ページが NFT 用の入力項目に切り替わります。NFT 画像をアップロードしたら、以下を入力します。

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>NFT モードを選択</p></figcaption></figure>

**NFT 名称**：NFT の名称。最大 32 文字。

**NFT シンボル**：NFT の略称。最大 10 文字。

**NFT 説明**：この NFT の紹介。

### 3. 連絡先を追加（任意）

プロジェクトの SNS リンクを表示する場合は「`連絡先を追加`」をオンにし、必要な項目を入力します。

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>連絡先を追加</p></figcaption></figure>

**公式サイト**：プロジェクトの公式サイトリンク。

**Telegram**：Telegram リンク。

**X（Twitter）**：X のリンク。

**Discord**：Discord リンク。

### 4. 詳細オプションを設定（任意）

詳細オプションを開くと、作成時に以下の権限を放棄するか決められます。

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>権限設定</p></figcaption></figure>

* **更新権限を放棄**：放棄後は NFT のメタデータ（名称、シンボル、画像など）を変更できなくなります。
* **凍結権限を放棄**：放棄後は保有者ウォレット内のトークンを凍結できなくなります。
* **追加発行権限を放棄**：放棄後は追加の供給量をミントできなくなります。

### 5. 「Confirm」をクリックして NFT を作成

すべての情報を確認し、「`Confirm`」をクリックします。ウォレットに取引確認が表示されるので、「`Confirm`」をクリックして費用を支払えば作成完了です。

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>ウォレットで確認</p></figcaption></figure>

### 6. NFT 情報を確認

作成に成功すると、NFT のトークンコントラクトアドレスが表示されるので、クリックしてコピーできます。

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>コントラクトアドレスの表示</p></figcaption></figure>

その後「`トークン管理`」に進み、NFT 一覧から作成した NFT を見つけて管理できます。ページ上部の検索ボックスにコントラクトアドレスを入力して直接検索することもできます。Solana のブロックエクスプローラー [https://solscan.io](https://solscan.io) でアドレスを検索しても確認できます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>ブロックエクスプローラーでのトークン情報</p></figcaption></figure>

## 結果と注意点

* ページにコントラクトアドレスが表示され、「トークン管理」の NFT 一覧または Solscan でそれを見つけられれば作成完了です。
* 権限は放棄後に復元できません。作成前にしっかり検討してください。

## よくある質問

### Q: Solana で NFT を作成するのにコントラクトのソース公開は必要ですか？

**A:** 不要です。Solana のトークンは公式に公開されたコントラクトから作成されるアカウントで、すべての SPL トークンが同じコントラクトを使います。

### Q: 作成後にウォレットで不明なトークンと表示されたり、画像が出ないのはなぜですか？

**A:** Phantom ウォレットの情報は遅延することがあり、ロゴや名称が表示されるまで時間がかかります。まず Solana のエクスプローラーでコントラクトアドレスを検索して確認してください。

### Q: 画像のアップロードに料金はかかりますか？

**A:** かかりません。プラットフォームは IPFS に保存し、アップロードは無料です。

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
