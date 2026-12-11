---
description: Solana トークンの追加発行、凍結、メタデータ更新の権限を放棄します。放棄後は復元できません。
---

# Solana 権限管理（追加発行、凍結、放棄）

このチュートリアルでは、GTokenTool で Solana トークンの 3 つの権限（追加発行、凍結、メタデータ更新）を放棄する方法を説明します。放棄すると、これらの設定が固定され、プロジェクト側も変更できなくなります。取引開始やコミュニティの信頼構築の前に、多くのプロジェクトが行う手順です。

* **追加発行権限を放棄**：総供給量が固定され、以降はトークンを追加発行できません。
* **凍結権限を放棄**：以降は保有者のトークンを凍結できなくなります。
* **更新権限を放棄**：トークン情報（名称、アイコンなど）が固定され、以降は変更できなくなります。

{% hint style="success" %}
GTokenTool で発行しロゴをアップロードしたトークンは、この 3 つの権限を持ちます。他のプラットフォームで発行したトークンは、2 つまたは 1 つの権限しか持たない場合があります。どのプラットフォームで作成されたトークンでも、GTokenTool で権限を放棄できます。
{% endhint %}

## 動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## 準備

1. このトークンの該当権限を持つ Solana ウォレット。現在権限を持つウォレットだけが署名して放棄できます。
2. 費用を支払える SOL（ページ上のサービス料は 0.05 SOL）。
3. 操作対象のトークンアドレス。

## 操作手順

### 1. 「権限を放棄」ページを開いてウォレットを接続

権限管理ページを開きます：[https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

ウォレットを接続し、ネットワークノードで **Main**（メインネット）を選択します。

<figure><img src="../../.gitbook/assets/en-soltok-auth-connect-modal.png" alt=""><figcaption><p>ウォレットを接続してメインネットを選択</p></figcaption></figure>

### 2. トークンアドレスを入力して読み込む

「トークンアドレス」にアドレスを入力して読み込みます。トークン情報（名称、トークン標準、総供給量）が表示され、下の「権限管理」エリアに、凍結権限の放棄、追加発行権限の放棄、更新権限の放棄の 3 項目が並びます。

<figure><img src="../../.gitbook/assets/en-soltok-auth-loaded.png" alt=""><figcaption><p>トークン情報を入力して読み込む</p></figcaption></figure>

### 3. 該当権限を持っているか確認

ある権限が操作可能なスイッチとして表示されていれば、現在のウォレットがその権限を持っており、放棄できます。

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>権限が未放棄の状態</p></figcaption></figure>

ある権限が「放棄済み」と表示されている場合、現在のウォレットはその権限を持たず、操作できません。自分が持つ権限だけを操作できます。

<figure><img src="../../.gitbook/assets/en-soltok-auth-revoked.png" alt=""><figcaption><p>放棄済みの状態</p></figcaption></figure>

### 4. 放棄する権限を選んで確認

放棄する権限のスイッチをオンにし、確認ボタン（現在の画面では「確認して署名」）をクリックすると、ウォレットに取引確認が表示されます。ウォレットで確認すると、操作成功の通知が表示されます。

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>ウォレットで確認</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>操作成功の通知</p></figcaption></figure>

{% hint style="warning" %}
少なくとも 1 つの権限スイッチをオンにしないと、確認ボタンはクリックできません。
{% endhint %}

## 結果と注意点

* 操作成功の通知後、トークンを再読み込みすると、該当権限が「放棄済み」と表示されます。
* 権限の放棄は永続的で、取り消せません。操作前に選択ミスがないか確認してください。
* 権限を放棄しても、トークンの通常の取引や送金には影響しません。

## よくある質問

### Q: 放棄した権限は復元できますか？

**A:** できません。一度放棄すると永続的に有効で、取り消せません。

### Q: なぜ権限を放棄するのですか？

**A:** プロジェクトの透明性を高め、コミュニティの信頼を強化できます。

### Q: どの権限の放棄が最も重要ですか？

**A:** 通常は Mint（追加発行）と Freeze（凍結）権限で、トークンの供給と保有者アカウントの安全を確保するために使われます。

### Q: 権限の放棄はトークン取引に影響しますか？

**A:** しません。トークンの通常の取引や送金には影響しません。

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
