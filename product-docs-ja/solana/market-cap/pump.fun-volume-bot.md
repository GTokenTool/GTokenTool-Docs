---
description: Pump.fun 時価総額管理ボットの完全な手順
hidden: true
---

# Pump.fun 時価総額管理ボット

Pump.fun 時価総額ボットは、pump.fun 内盤の自動取引と一括取引に対応するボットシステムで、設定した目標価格に従って売買できます。複数アカウントを管理し、一括取引を効率よく実行して、取引コストと時間を削減し、資金効率を最適化します。

## 動画デモ

{% embed url="https://youtu.be/wwexq1wDYP0" %}
動画チュートリアル
{% endembed %}

Pump.fun 時価総額ボットの一括取引ツールで、複数アカウントを簡単に管理し、一括取引を効率よく実行して、取引コストと時間を削減し、資金効率を最適化できます。

## 準備

1. パソコンまたはスマートフォン
2. Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）
3. 一括取引するウォレットの秘密鍵
4. 一括取引に必要なトークン
5. 取引 Gas を支払う SOL

## 注意点

1. ボットは`シングルルート`モードです。つまり SOL のプールでは SOL でのみ取引できます。
2. 現在 pump のプールに対応しています。
3. 開場直後のトークンは価格が不安定で、取引を成功させるには`スリッページを上げる`必要がよくあります。
4. 取引失敗の主な原因は次のとおりです。残高不足（パラメータの入力ミスを確認）、取引の期限切れ（ノードが遅い）、手順どおりに操作していない（プールを確認せず取引を開始したなど）、マイナー手数料が低い（手数料を増やせます）。
5. 秘密鍵はプラットフォームに保存されず、すべての操作はフロントエンドで実行されます。安心してご利用ください。心配な場合は新しいウォレットで操作してください。

## Pump.fun 時価総額管理ボットの手順

### 1. ウォレットを接続

Pump.fun 時価総額管理ボットのページへ：[https://sol.gtokentool.com/zh-CN/market/pumpMarket](https://sol.gtokentool.com/zh-CN/market/pumpMarket)。右上のウォレット接続をクリックし、Main ネットワークを選択します。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-33-41.png" alt=""><figcaption></figcaption></figure>

### 2. 一括取引するトークンを入力

トークンのコントラクトを入力して検索し、対象トークンを選択します。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-36-33.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-13.png" alt=""><figcaption></figcaption></figure>

### 3. 取引プールの現在価格を確認

トークンを選んだら画面最下部のログまでスクロールし、現在の取引プールのトークン価格を確認します。`ログをクリア`をクリックするとログ情報を消せます。消去後に再度プールの現在価格を確認したい場合は、`プールを確認`ボタンをクリックします。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-38-28.png" alt=""><figcaption></figcaption></figure>

### 4. 一括ウォレットをインポート

一括ウォレットをインポートし、ウォレット残高を照会します。`ウォレットを更新`で残高を更新できます。`すべて削除`で全ウォレットを削除できます。ウォレットをチェックして`すべて売却`をクリックすると、選択したウォレット内の対象トークンをすべて直接売却できます。`削除`操作ボタンでウォレットを個別に削除できます。`売却`で該当ウォレット内の対象トークンをすべて売却できます。対象トークン横の更新アイコンで、ウォレット内の対象トークン残高を更新できます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-39-42.png" alt=""><figcaption></figcaption></figure>

### 5. 関連パラメータを設定

**取引モード：**価格押し上げ→トークン購入、売り崩し→トークン売却、出来高生成→ランダムな購入と売却。

**目標価格：**価格押し上げモードでは<mark style="color:purple;">目標価格は現在のトークン価格より高く</mark>します。売り崩しモードでは<mark style="color:purple;">目標価格は現在のトークン価格より低く</mark>します。

**金額：**価格押し上げモードでは、ここに入力する金額が使用する SOL 数量です。売り崩しモードでは、ここに入力する金額が売却するトークン数量です。

* **全部：**全てのトークンを一度に売却し、価格とスリッページを無視します。
* **ランダム：**設定した金額範囲に従ってランダムに購入 / 売却します。
* **固定：**固定の SOL 額で購入するか、固定数量のトークンを売却します。

**購入確率（%）：**出来高生成モードで購入を実行する確率。

**売却確率（%）：**出来高生成モードで売却を実行する確率。

**購入金額：**購入するトークンの金額範囲。

**売却金額の割合（%）：**売却するトークンの割合。

**売却トークンの最小しきい値：**対象トークンがいくつ残ると売却せず購入だけになるか。

**実行間隔：**各購入または売却の間隔（秒）。

**スリッページ：**各取引で許容する最大のコスト劣化。上場直後のトークンは高めにします。

**Gas：**取引速度をある程度決めます。マイナー手数料が多いほど、原則として速くなります。

* デフォルト：追加で 500,000 gas、約 0.000175 SOL。
* 高速：追加で 1,000,000 gas、約 0.00035 SOL。
* その他：カスタム gas を入力できます。

**出来高生成ラウンド数：**取引回数を設定します。<mark style="color:purple;">設定すると指定回数で自動停止し、手動停止は不要です。</mark>全ウォレットを 1 周すると 1 ラウンドです。

**マルチスレッド：**オンにするとウォレット同士が競合し、新しいウォレットの取引失敗は正常です。1 周すれば解消します。

{% hint style="warning" %}
ノードが要求するスレッド数に合わない場合は、プライベートノードを購入してください。

停止スレッドをクリックしても止まらない場合は、停止を数回クリックしてください。すべて売り崩しを選ぶと自動停止します。
{% endhint %}

**価格押し上げモードのパラメータ例：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-41-57.png" alt=""><figcaption></figcaption></figure>

**売り崩しモードのパラメータ例：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-49-31.png" alt=""><figcaption></figcaption></figure>

**出来高生成モードのパラメータ例：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-51-18.png" alt=""><figcaption></figcaption></figure>

### 6. 一括取引を開始

ウォレットをチェックして`開始`をクリックすると取引が始まります。取引ログをリアルタイムで確認できます。終了後、ログの`ハッシュを表示`をクリックしてハッシュをコピーし、[ブロックエクスプローラー](https://solscan.io/) で取引記録を確認できます。対象トークン横の更新アイコンで取引が成功したか確認することもできます。

**価格押し上げモードの例：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-47-29.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**注意**：このボットは主に PUMP 内盤のトークンを取引します。すでに Raydium へローンチ済みの場合は、別のボットを使い、Raydium AMM を選択してください。
{% endhint %}

## よくある質問

### Q: プールが見つからないのはなぜですか？

**A:** 現在、ボットは Token2022 のトークンに対応していません。この種類のトークンはプールが見つからない場合があります。

### Q: 複数アドレスでサンドイッチ対策出来高生成を行う場合、回数は 1 アドレスあたりですか、合計ですか？

**A:** 全アドレスの合計回数です。各アドレスが買い + 売りを 1 回行うと 1 回です。全ウォレットを順に回し、合計回数が設定値に達するまで続けます。

### Q: このボットで新規ミームコインを狙えますか？

**A:** 時価総額管理ボットはプロジェクト側の価格管理用で、新規ミームコインを狙うためのものではありません。取引に使うことはできますが、市販の PEPE BOT のように素早く売買する機能は現時点ではありません。

### Q: 最大でいくつのウォレットをインポートできますか？

**A:** 操作の安定性とスムーズさを確保するため、一度にインポートするウォレットは 100 個未満を推奨します。

### Q: プラットフォームは秘密鍵を取得しますか？

**A:** 絶対にありません。秘密鍵はプラットフォームに保存されず、すべての操作はフロントエンドで実行されます。安心してご利用ください。心配な場合は新しいウォレットで操作してください。

[_**GTokenTool | トークン作成、一括エアドロップ、マーケットメイクボットなどの Solana ツール集**_](https://sol.gtokentool.com)

**安全でオープンソース。Solana ユーザーに最も便利なワンストップ体験を。**

GTokenTool コミュニティ：

Telegram：[**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook：[**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github：[**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube：[**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">は、理由の如何を問わず、本告知を随時変更・取消する権利を留保します。事前の通知は行いません。本情報は参考目的であり、GTokenTool は本プラットフォーム上のいかなる仮想資産、製品、キャンペーンについても推奨・保証を行いません。仮想資産は価格変動が大きく、取引には大きなリスクが伴います。慎重に判断してください。</mark>_
