---
description: TON テストネットトークンの取得手順
---

# TON テストネットトークンの取得

テストネット TON は TON テストネットでの発行や一括送金などのテストにのみ使い、実際の価値はありません。Telegram のテストトークンボットで、1 回に 5 テストネット TON を受け取れます。以下、取得と着金確認の手順を説明します。

## 準備

1. Tonkeeper をインストールし、テストネットに切り替え済み（[Tonkeeper ウォレットのインストール](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）。
2. Telegram アカウント。
3. Tonkeeper のテストネットウォレットアドレスをコピーしておく。

## 操作手順

### 1. テストトークン取得ボットを開く

取得先：[https://t.me/testgiver_ton_bot](https://t.me/testgiver_ton_bot) をクリックし、「`メッセージを送信`」をクリックします。

<figure><img src="../.gitbook/assets/en-ton2-telegram-faucet.png" alt="" width="563"><figcaption></figcaption></figure>

### 2. Telegram で「開始」をクリック

Telegram のダイアログに進み、下部の「`開始`」をクリックします。

<figure><img src="../.gitbook/assets/image (334).png" alt="" width="563"><figcaption></figcaption></figure>

### 3. 5 TON のテストトークン取得を選択

メッセージが届くので、「`Get 5 TON in testnet`」を選びます。

<figure><img src="../.gitbook/assets/image (335).png" alt="" width="563"><figcaption></figcaption></figure>

### 4. 認証コードを入力

画像に表示された認証コードを入力して送信します。

<figure><img src="../.gitbook/assets/image (337).png" alt="" width="563"><figcaption></figcaption></figure>

### 5. ウォレットアドレスを送信

ウォレットアドレスをコピーして送信すれば完了です。

<figure><img src="../.gitbook/assets/image (339).png" alt="" width="563"><figcaption></figcaption></figure>

## 結果と注意点

* 5 TON のテストトークンを受け取れば取得成功です。届かない場合は、ウォレットがテストネットに切り替わっているか確認してください。テストネットでのみ表示されます。
* GTokenTool の TON サイトでテストネットを使う場合は、URL の末尾に `?testnet` を付けます（例 [https://ton.gtokentool.com/create?testnet](https://ton.gtokentool.com/create?testnet)）。メインネットに戻すときはこのパラメータを外します。
* テストトークンに実際の価値はありません。メインネットの取引に使わないでください。

## よくある質問

### Q: 一度にいくつ取得できますか？

**A:** 1 回 5 TON のテストトークンです。使い切ったら再度取得できます。

### Q: ウォレットにテストトークンが届かないのはなぜ？

**A:** まずウォレットがテストネットに切り替わっているか確認してください。テストネットの資産はメインネットでは見えません。

### Q: GTokenTool でテストネットに切り替えるには？

**A:** URL の末尾に `?testnet` を付けます（例 [https://ton.gtokentool.com/send?testnet](https://ton.gtokentool.com/send?testnet)）。メインネットに戻すときは外します。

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
