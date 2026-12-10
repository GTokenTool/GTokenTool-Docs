# コントラクトのバニティアドレス作成チュートリアル

{% hint style="success" %}
コントラクトのバニティアドレスは CREATE2 で事前に算出します。デプロイ前に salt を走査し、前方一致または後方一致したアドレスが見つかってからデプロイします。アドレスは作成した時点で確定し、後から変更できません。コントラクトの安全性にも影響しません。\
ツール入口：https://www.gtokentool.com/tool/vanity?chainId=56
{% endhint %}

## コントラクトのバニティアドレス作成手順

### 1. トークン作成ページを開く

ここでは標準トークンを選び、トークン名などを入力します。

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-51-51.jpg" alt=""><figcaption><p>トークンを作成</p></figcaption></figure>

### 2. 作成をクリックしてバニティアドレス生成ツールを開く

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-50-38.jpg" alt=""><figcaption><p>バニティアドレス生成ツールを開く</p></figcaption></figure>

### 3. 希望するバニティアドレスを入力

前方一致か後方一致を選べます。ここでは後方一致で 9999 を選び、スキャンをクリックします。

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-56-10.jpg" alt=""><figcaption><p>希望するバニティアドレスを入力</p></figcaption></figure>

### 4. コントラクトアドレスを確認して作成を確定

スキャンが終わり、上部の予定アドレスの末尾に 9999 が表示されていれば成功です。「作成を確定」をクリックすると、コントラクトの末尾が 9999 になります。

<figure><img src="../.gitbook/assets/photo_2025-04-03_11-58-13.jpg" alt=""><figcaption><p>作成を確定</p></figcaption></figure>

### GTokenTool へのリンク <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram**：[公式グループに参加](https://t.me/gtokentool)
* **X（Twitter）**：[最新情報をフォロー](https://x.com/gtokentool)
* **公式ドキュメント**：[GitBook ドキュメント](https://docs.gtokentool.com/)
* **ソースコード**：[GitHub リポジトリ](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **動画チュートリアル**：[YouTube チャンネル](https://www.youtube.com/@GTokenTool)

> リスクと免責事項
>
> GTokenTool は、理由の如何を問わず、本告知を随時変更・取消する権利を留保します。事前の通知は行いません。
>
> 本情報は参考目的であり、GTokenTool は本プラットフォーム上のいかなる仮想資産、製品、キャンペーンについても推奨・保証を行いません。仮想資産は価格変動が大きく、取引には大きなリスクが伴います。**慎重に判断してください。**
