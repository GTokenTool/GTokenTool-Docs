---
description: Sui 一括送金：1 つのウォレットから複数アドレスへ SUI またはトークンを配布します。
---

# Sui 一括送金

GTokenTool の一括配布ツールには 4 つのモードがあります。**1 対多、多対 1、多対多、中継送金**。このチュートリアルでは最もよく使う「1 対多」を説明します。1 つのウォレットから複数アドレスへ SUI またはトークンを一括送信します。アドレスの貼り付け、または Excel / CSV / TXT 名簿のアップロードに対応し、金額を統一することも範囲ランダムにすることもできます。

プラットフォームのサービス料は **2 SUI / 件**（ページ表示が基準）で、ネットワーク Gas は別途です。

## 動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備

1. Sui Wallet（現名称 Slush）をインストール：[Sui Wallet のインストールと使い方](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. ウォレットに十分な SUI。送金額のほか、サービス料とネットワーク Gas も必要です。
3. 受取アドレス一覧（1 行に 1 アドレス、金額付きでも可）。

## 操作手順

### 1. 一括送金ページを開く

一括送金：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

右上でネットワークが「メインネット」であることを確認し、「ウォレットを接続」をクリックします。右側の「本モジュール」で 4 つのモードを切り替えられ、現在は「1 対多」です。

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="右上でウォレットを接続"><figcaption><p>右上でメインネットを確認し「ウォレットを接続」</p></figcaption></figure>

### 2. 送信するトークンを選択

「エアドロップ対象」でトークンをクリックし、送る SUI または特定のトークンを選びます。右側にトークン種別、精度、ウォレット残高が表示されます。

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="エアドロップトークンを選択"><figcaption><p>エアドロップ対象：トークンを選択して残高を確認</p></figcaption></figure>

### 3. 受取アドレスを入力

「受取アドレス」に 1 行ずつアドレスと金額（`アドレス,金額`）を入力します。次の方法も使えます。

* **ファイルをアップロード**：Excel / CSV / TXT（アドレスと金額の 2 列）をインポート。
* **直接貼り付け**：1 行に 1 つ、またはカンマ / スペース区切り。
* アドレスだけ入力した場合は、右側の「統一金額」でまとめて補えます。

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="受取アドレスを入力"><figcaption><p>受取アドレス：ファイルをアップロード、または 1 行ずつアドレスと金額を入力</p></figcaption></figure>

### 4. 金額を設定

「金額」で「統一金額」または「範囲ランダム」を選び、金額を入力して「N 件すべてに適用」をクリックします。

* **統一金額**：すべてのアドレスに同じ数量。
* **範囲ランダム**：最小 / 最大の間でアドレスごとにランダム生成。

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="金額を設定"><figcaption><p>金額：統一金額または範囲ランダムをすべてに適用</p></figcaption></figure>

### 5. 送信してウォレットで確認

受取アドレスと金額（数は左側のアドレスと 1 行ずつ対応）を確認し、送信ボタンをクリックしてウォレットで取引を確認します。

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="費用と送信"><figcaption><p>費用エリア：合計とサービス料を確認して送信</p></figcaption></figure>

## 結果と注意点

* 成功が表示され、Suiscan で該当取引を確認できれば、そのバッチは送信済みです。
* サービス料は **2 SUI / 件**（ページ表示が基準）で、ネットワーク Gas は別途です。
* アドレスと金額は必ず 1 行ずつ対応させてください。数が一致しないと検証に失敗します。
* Excel / CSV / TXT 名簿のアップロードにも、直接貼り付けにも対応します。送信前にページでアドレスを確認してください。
* アドレスが多い場合はバッチ処理され、ウォレットでバッチごとに確認が必要です。

## よくある質問

### Q: アドレスごとに違う金額を送れますか？

**A:** 送れます。「アドレス,金額」を 1 行ずつ入力するか、「範囲ランダム」で異なる金額を一括生成します。

### Q: どの名簿形式に対応していますか？

**A:** 直接貼り付け、Excel、CSV、TXT に対応します。表にはアドレスと金額の 2 列が必要で、ページにテンプレートのダウンロードがあります。

### Q: 他の 3 モードはどこにありますか？

**A:** 右側の「本モジュール」で「多対 1、多対多送金、中継送金」に切り替えられます。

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
