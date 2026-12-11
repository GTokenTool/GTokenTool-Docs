---
hidden: true
---

# Solana 自動売却

## 準備

1. パソコンまたはスマートフォン
2. Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）
3. 一括取引するウォレットの秘密鍵
4. 一括取引に必要なトークン
5. 取引 Gas を支払う SOL

## 注意点

1. ボットは`シングルルート`モードです。つまり SOL のプールでは SOL でのみ取引できます。
2. ボットはすべてのプール種別に対応しています。
3. 開場直後のトークンは価格が不安定で、取引を成功させるには`スリッページを上げる`必要がよくあります。
4. 取引失敗の主な原因は次のとおりです。残高不足（パラメータの入力ミスを確認）、取引の期限切れ（ノードが遅い）、手順どおりに操作していない（プールを確認せず取引を開始したなど）、マイナー手数料が低い（手数料を増やせます）。
5. 秘密鍵はプラットフォームに保存されず、すべての操作はフロントエンドで実行されます。安心してご利用ください。心配な場合は新しいウォレットで操作してください。

## Solana 自動売却の操作フロー

### 1. ウォレットを接続

Solana 自動売却ページへ：[https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell)。右上のウォレット接続をクリックし、Main ネットワークを選択します。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. 一括取引するトークンを入力

トークンのコントラクトを入力して検索し、対象トークンを選択します。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

その後、対応する基軸トークンを選択します。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. 取引プール ID を確認

トークンを選んだら画面最下部のログまでスクロールし、現在の取引プール ID と現在価格を確認します。`ログをクリア`をクリックするとログ情報を消せます。消去後に再度プール ID を確認したい場合は、`プールを確認`ボタンをクリックします。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. 関連パラメータを設定

**取引モード：**&#x5148;買ってから売る、売るだけ。

**金額：**&#x56DB;つの方式から選べます。

* 全部：すべてのトークンを一度に購入し、価格とスリッページを無視します。
* ランダム：設定した金額範囲に従ってランダムに購入します。
* 固定：固定の SOL 額で購入します。
* ランダム割合：設定した割合範囲に従ってランダムに購入します。

**売却数量（%）：**&#x58F2;却金額の割合。

**価格変動（%）：**&#x58F2;却時の価格を設定します。<mark style="color:purple;">先に買ってから売る</mark>：価格変動が 2% で、価格 100 のときに買った場合、価格 102 で売却します。<mark style="color:purple;">売るだけ</mark>：価格変動が 2% で現在価格が 100 なら、売却価格は 102 になり、すべてのウォレットが 102 で売却します。<mark style="color:purple;">設定した売却時間内にこの価格に達しない場合は、売却時間到達時点の価格で売却します。</mark>

**売却時間：**&#x5404;購入後に売却を実行するまでの間隔（秒）。

**実行間隔：**&#x30A6;ォレット間の実行間隔（秒）。

**スリッページ：**&#x5404;取引で許容する最大のコスト劣化。上場直後のトークンは高めにします。

**RPC：**&#x30C7;フォルトのノードは公共ノードで速度が遅いため、速度を上げたい場合は自分の RPC ノードを入力できます。

**PUMP でプールを確認できない**：PUMP でプールを確認できないときにこのオプションをオンにします。

**DEX を自動選択**：DEX が分かっている場合は手動で選択できます。分からない場合はこのオプションをオンにします。<mark style="color:purple;">手動で選んだ DEX で取引が成功しない場合は、自動選択に切り替えて再試行してください。</mark>

**Gas：**&#x53D6;引速度をある程度決めます。マイナー手数料が多いほど、原則として速くなります。

* デフォルト：追加で 500,000 gas、約 0.000175 SOL。
* 高速：追加で 1,000,000 gas、約 0.00035 SOL。
* その他：カスタム gas を入力できます。

{% hint style="warning" %}
ノードが要求するスレッド数に合わない場合は、専用ノードを購入してください。

「停止」をクリックしてもスレッドが止まらない場合は、数回クリックしてください。すべて売却を選ぶと自動停止します。
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. 一括ウォレットをインポートし、パラメータを設定

一括ウォレットをインポートし、残高を照会します。`ウォレットを更新`で残高を更新でき、`削除`操作ボタンでウォレットを削除でき、売却をクリックすると個別ウォレットの売却を操作できます。`価格変動`と`売却時間`を入力します。<mark style="color:purple;">上で設定済みの場合は個別設定しなくてもよく、その場合はすべてのウォレットが上の設定を共通で使います。ウォレットごとに個別設定することもできます。</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. 一括取引を開始

取引ログをリアルタイムで確認できます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | トークン作成、一括エアドロップ、マーケットメイクボットなどの Solana ツール集**_](https://sol.gtokentool.com)

**安全でオープンソース。Solana ユーザーに最も便利なワンストップ体験を。**



GTokenTool コミュニティ：

Telegram：[**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter:  [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook：[**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github：[**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube：[**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">は、理由の如何を問わず、本告知を随時変更・取消する権利を留保します。事前の通知は行いません。本情報は参考目的であり、GTokenTool は本プラットフォーム上のいかなる仮想資産、製品、キャンペーンについても推奨・保証を行いません。仮想資産は価格変動が大きく、取引には大きなリスクが伴います。慎重に判断してください。</mark>_
