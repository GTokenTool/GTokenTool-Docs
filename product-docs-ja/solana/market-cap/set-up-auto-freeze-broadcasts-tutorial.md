---
description: 自動凍結の通知を Telegram グループへ送信します。
---

# 自動凍結通知の設定

自動凍結は、監視で検知した状況を指定の Telegram グループへ送り、確認してから処理できます。自動凍結と組み合わせて使うこともできます。この機能を使うには、まずグループ ID を取得し、通知ボットをグループへ招待してから、自動凍結ページに戻って通知をオンにし、グループ ID を入力します。

## 準備

1. 利用可能な Telegram アカウントと、通知を受け取るグループ（まずテスト用グループを推奨）。
2. グループ ID。ボットで取得できます。方法は以下の手順を参照してください。スーパーグループの ID は通常 `-100` で始まります。
3. 自動凍結ページを開き、「グループ ID」を入力できる状態にしておきます。設定方法は [Solana 自動凍結](solana-auto-freeze-tutorial.md) を参照してください。

## 操作手順

### 1. Telegram グループ ID を取得

グループに <mark style="color:purple;">@raw\_data\_bot</mark> を招待し、`/start` を送信します。グループの完全な情報が返り、その中にグループ ID が含まれます。グループ ID を控えておき、後で自動凍結ページに入力します。

例（数字はプレースホルダーです。ご自身のグループ ID に置き換えてください）：

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` が入力するグループ ID です。スーパーグループの場合、通常 `-100` で始まります。

### 2. 自動凍結通知ボットを招待

同じグループに <mark style="color:purple;">@OfflineTxBot</mark> を招待します。招待後、自動凍結ページで「Telegram 通知」をオンにしてグループ ID を入力すると、通知が有効になります。

### 3. 自動凍結ページで通知をオンにしてグループ ID を入力

自動凍結ページを開きます：[https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

「監視設定」で「詳細設定」を開きます（任意、デフォルトは折りたたみ）。このページの「Telegram 通知」はデフォルトでオフなので手動でオンにし、「グループ ID」に前の手順でコピーした ID を入力します。プレースホルダーは「Telegram グループ ID を入力」です。

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Telegram 通知をオンにしてグループ ID を入力"><figcaption><p>自動凍結ページは Telegram 通知がデフォルトでオフ。オンにして「グループ ID」を入力</p></figcaption></figure>

自動凍結と Telegram 通知は独立した 2 つのスイッチです。通知だけ送る、自動凍結だけ有効にする、両方を有効にする、のいずれも可能です。入力後はページを開いたままにしてください。下図は旧形式の通知例で、メッセージ構造の参考用です。今回の操作結果ではありません。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram 自動凍結通知の例"><figcaption><p>Telegram 通知形式の例（今回の操作結果ではありません）</p></figcaption></figure>

## 結果と注意点

* グループ ID の誤り、<mark style="color:purple;">@OfflineTxBot</mark> の未招待、「Telegram 通知」がオフのいずれかがあると、メッセージが届かない場合があります。
* 自動凍結ページの Telegram 通知はデフォルトでオフです。フォローセールページ（デフォルトでオン）とは異なり、先にスイッチをオンにしてからグループ ID を入力する必要があります。
* 自動凍結の実行中は自動凍結ページを開いたままにしてください。監視と通知が中断される場合があります。
* 実際の個人 ID やグループ ID を公開の場に投稿しないでください。

## よくある質問

### Q: 通知が届かないのはなぜですか？

**A:** 次の順に確認してください。<mark style="color:purple;">@OfflineTxBot</mark> をグループへ招待済みか。自動凍結ページで「詳細設定」を開き、「Telegram 通知」をオンにして正しいグループ ID を入力したか。監視を開始し、ページを開いたままにしているか。

### Q: 自動凍結を有効にせず、Telegram 通知だけオンにできますか？

**A:** できます。ページにも、自動凍結と Telegram 通知は独立した 2 つのスイッチで、通知だけ送ることも両方オンにすることもできるとあります。

### Q: 自動凍結ページのどこにグループ ID を入力しますか？

**A:** [Solana 自動凍結](solana-auto-freeze-tutorial.md) のページで「詳細設定」を開き、「Telegram 通知」と「グループ ID」を使います。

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
