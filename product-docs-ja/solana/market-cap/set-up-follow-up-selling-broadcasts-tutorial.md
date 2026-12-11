---
description: フォローセールボットの実行結果を Telegram グループへ送信します。
---

# フォローセール通知の設定

フォローセールボットは、捕捉した買い注文と売却結果を指定の Telegram グループへ送信できます。この機能を使うには、まずグループ ID を取得し、通知ボットをグループへ招待してから、フォローセールページに戻ってグループ ID を入力します。

## 準備

1. 利用可能な Telegram アカウントと、通知を受け取るグループ（まずテスト用グループを推奨）。
2. グループ ID。ボットで取得できます。方法は以下の手順を参照してください。スーパーグループの ID は通常 `-100` で始まります。
3. フォローセールボットのページを開き、「グループ ID」を入力できる状態にしておきます。設定方法は [Solana フォローセールボット](solana-follow-up-robot-tutorial.md) を参照してください。

## 操作手順

### 1. Telegram グループ ID を取得

グループに <mark style="color:purple;">@raw\_data\_bot</mark> を招待し、`/start` を送信します。グループの完全な情報が返り、その中にグループ ID が含まれます。グループ ID を控えておき、後でフォローセールページに入力します。

例（数字はプレースホルダーです。ご自身のグループ ID に置き換えてください）：

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` が入力するグループ ID です。スーパーグループの場合、通常 `-100` で始まります。

### 2. フォローセール通知ボットを招待

同じグループに <mark style="color:purple;">@hdjfnmdbot</mark> を招待します。招待後、フォローセールページで通知をオンにしてグループ ID を入力すると、通知が有効になります。

### 3. フォローセールページでグループ ID を入力

フォローセールボットのページを開きます：[https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

「売却ルール」の下にある「通知とインフラ」を開きます。これは任意項目で、入力しなくても監視は正常に動作します。フォローセールページでは「Telegram 通知」がデフォルトでオンです。「グループ ID」に前の手順でコピーした ID を入力します。プレースホルダーは「Telegram グループ ID を入力」です。

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="通知とインフラの Telegram 通知とグループ ID"><figcaption><p>「グループ ID」にご自身の Telegram グループ ID を入力</p></figcaption></figure>

入力後、監視を開始してページを開いたままにします。設定が正しければ、グループに売却関連のメッセージが届きます。下図は旧形式の通知例で、メッセージ構造の参考用です。今回の操作結果ではありません。

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Telegram 売却メッセージの例"><figcaption><p>Telegram 通知形式の例（今回の操作結果ではありません）</p></figcaption></figure>

## 結果と注意点

* グループ ID の誤り、<mark style="color:purple;">@hdjfnmdbot</mark> の未招待、「Telegram 通知」がオフのいずれかがあると、メッセージが届かない場合があります。
* 「通知とインフラ」は任意です。グループ ID を入力しなくても監視は正常に動作し、Telegram へ通知されないだけです。
* フォローセールの実行中はページを開いたままにしてください。監視と通知が中断される場合があります。
* 実際の個人 ID やグループ ID を公開の場に投稿しないでください。

## よくある質問

### Q: 通知が届かないのはなぜですか？

**A:** 次の順に確認してください。<mark style="color:purple;">@hdjfnmdbot</mark> をグループへ招待済みか。フォローセールページで「Telegram 通知」をオンにし、正しいグループ ID を入力したか。監視を開始し、ページを開いたままにしているか。

### Q: グループ ID なしでフォローセールできますか？

**A:** できます。ページにも「任意設定で、入力しなくても監視は正常に動作します」とあります。グループ ID は Telegram へ通知するかどうかだけに影響します。

### Q: フォローセールページのどこにグループ ID を入力しますか？

**A:** [Solana フォローセールボット](solana-follow-up-robot-tutorial.md) のページで「通知とインフラ」を開き、「Telegram 通知」と「グループ ID」を使います。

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
