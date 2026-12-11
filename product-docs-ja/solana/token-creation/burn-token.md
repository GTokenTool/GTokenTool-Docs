---
description: 現在のウォレットから指定数量のトークンをバーンし、総供給量を減らします。バーンは取り消せません。
---

# Solana トークンのバーン

GTokenTool のトークンバーンツールは、ウォレット内のトークンを焼却します。バーンするとその分が現在のウォレットから永久に削除され、トークンの総供給量も減ります。コントラクトを書く必要はなく、トークンを選び、数量を入力してウォレットで確認するだけです。

プロジェクトはデフレ計画やバーンイベントに使って、コミュニティへ長期的なコミットを示すことがよくあります。ただし、バーン自体が価格上昇を保証するものではありません。

## 準備

1. Solana ウォレット（Phantom など。[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 十分な SOL。バーン費用は 0.01 SOL で、オンチェーンネットワーク費は接続中のウォレットが別途支払います。
3. バーンするトークンのコントラクトアドレスと、焼却する数量。トークンは接続中のウォレットにある必要があります。

## 操作手順

### 1. ウォレットを接続

[GTokenTool](https://www.gtokentool.com) のトークンバーンページを開きます：[https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

右上の「ウォレットを接続」をクリックし、Phantom を選び、ネットワークノードで **Main**（メインネット）を選択します。下図はテストネットでの例です。実際の操作では Main を選んでください。

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>ウォレットを接続してネットワークを選択</p></figcaption></figure>

### 2. バーンするトークンを入力

トークンアドレス欄にバーンするトークンのアドレスを入力します。読み込みが完了するとトークン情報が表示されるので、目的のトークンか確認してください。

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>トークンを入力して情報を読み込む</p></figcaption></figure>

### 3. バーン数量を設定

「バーン数量」に直接数量を入力するか、25%、50%、75%、全部をクリックして比率で自動入力します。入力欄の下には現在のウォレットのバーン可能残高が表示されるので、それで確認できます。

{% hint style="warning" %}
バーンは取り消せません。焼却したトークンは永久に流通から外れ、復元できません。
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>バーン数量を入力または選択</p></figcaption></figure>

### 4. バーンを送信

数量をもう一度確認し、「`バーンを確定`」をクリックして、表示されるウォレットウィンドウで取引を確認します。完了するとバーン成功の通知が表示されます。


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>ウォレットで確認</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>バーン成功の通知</p></figcaption></figure>

## 結果と注意点

* バーン成功の通知後、ウォレットのトークン残高とトークン総供給量がそれぞれ減少します。
* バーン前に、その目的とプロジェクトの経済モデルへの影響を十分理解していることを確認してください。
* バーンは不可逆で、実行すると焼却したトークンは永久に流通から外れます。送信前に数量を必ず確認してください。数量を誤ると予期しない経済的損失につながる可能性があります。

## よくある質問

### Q: アカウントを閉じるとは何ですか？

**A:** 新しいトークンを受け取るたびに、Solana はあなたのアドレス下に対応するトークン保管アカウントを自動で開設します。「アカウントを閉じる」は、そのアカウント内のトークンをすべてバーンし、アカウントを閉じる操作です。ウォレット本体には影響しないので安心してください。

### Q: NFT はバーンできますか？

**A:** ここでいう NFT は、流動性追加で得た LP 証明を指します。Orca で流動性を追加して得られる NFT は現在バーン（プール焼却）に対応していません。現在バーンできるのは Raydium と Meteora の LP です。

### Q: プールを焼却した後に流動性を撤回できますか？

**A:** できません。プール焼却後は永久に流動性を撤回できなくなります。

### Q: バーンは取り消せますか？

**A:** できません。バーン後、トークンは永久に削除され復元できません。

### Q: バーンすると価格は上がりますか？

**A:** バーン自体は価格上昇を保証しませんが、供給の減少が希少性を生む可能性はあります。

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
