---
description: 時価総額ボット（旧版）：旧インターフェースと手順
---

# 時価総額ボット（旧版）

> これは時価総額ボットの旧版チュートリアルです。新版が公開済みです。画面と機能は [時価総額ボット](market-cap-robot.md) を参照してください。

## 時価総額ボットの動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## 時価総額ボットが対応するチェーンと Swap

* ETH: Uniswap V2、Uniswap V3
* BSC: PancakeSwap V2、PancakeSwap V3、PancakeSwap V4(CLAMM)、FOUR、Flap
* ARB: Uniswap V2、Uniswap V3
* BASE: Uniswap V2、Uniswap V3
* Polygon: QuickSwap V2、Uniswap V2、Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2、Uniswap V3、Flap

## 時価総額ボットの操作手順

### 1. ウォレットを接続

時価総額ボット：[https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

時価総額ボットのページに入り、右上のウォレット接続をクリックして（MetaMask を選択）、パブリックチェーンを選びます。この例では BSC テストネットで説明します。不要な損失を避けるため、ウォレット内のネットワークが選択したチェーンと一致していることを確認してください。

<mark style="color:purple;">非メンバー費用：0.0001 BNB / 取引。チェーンごとに料金が異なるため、実際の表示を基準にしてください。</mark>「`メンバー特典を解除`」をクリックすると、メンバーシップ開通ページへ移動できます。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>ウォレットを接続</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>パブリックチェーンを選択</p></figcaption></figure>

### 2. 基本設定

取引所を選び、トークンアドレスを入力し、対応するプール種別を選択または入力します。PancakeSwap V3 を選ぶ場合は、対応するプールの手数料レベルも選択します。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>トークン情報を設定</p></figcaption></figure>

設定後、「`プールを確認`」をクリックしてプール情報が正しいか確認します。プールの確認に失敗した場合は、プール情報に誤りがないか確認してください。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>プールを確認</p></figcaption></figure>

### 3. 取引モードを選択してパラメータを設定

ここでは 4 つのモードを選べます。価格を押し上げる、価格を下げる、出来高生成、高値売り・安値買いです。

#### 価格押し上げモード：

* **購入計算方式：**&#x91D1;額、数量（両側に同じ数値を入れると固定値）
* **時間間隔：**&#x9ED8;認 8〜15 秒。変更可能
* **スリッページ：**&#x5FC5;須。必要に応じて設定
* **詳細設定：**&#x4EFB;意
* **ウォレットの使い方：**&#x9806;序、ランダム
* **目標価格：**&#x76EE;標価格に達するとプログラムを停止（<mark style="color:purple;">価格押し上げモードの目標価格は現在価格より大きい必要があります</mark>）
* **gasLimit**_**gasPrice**_**ウォレット同時取引：**&#x8907;数ウォレットで同時に売買（<mark style="color:purple;">価格押し上げモードは一括購入のみ対応。購入計算方式は金額を選ぶ必要があります</mark>）。実行回数を設定できます（デフォルト 1 回）

ウォレット同時取引を使う場合は、先に「`承認`」をクリックし、次に「`一括購入`」をクリックします。

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>価格押し上げモードのパラメータ設定</p></figcaption></figure>

#### 価格押し下げモード：

* **売却計算方式：**&#x767E;分比、金額、数量（両側に同じ数値を入れると固定値）
* **時間間隔：**&#x9ED8;認 8〜15 秒。変更可能
* **スリッページ：**&#x5FC5;須。必要に応じて設定
* **詳細設定：**&#x4EFB;意
* **ウォレットの使い方：**&#x9806;序、ランダム
* **目標価格：**&#x76EE;標価格に達するとプログラムを停止（<mark style="color:purple;">価格押し下げモードの目標価格は現在価格より小さい必要があります</mark>）
* **gasLimit**_**gasPrice**_**ウォレット同時取引：**&#x8907;数ウォレットで同時に売買（<mark style="color:purple;">価格押し下げモードは一括売却のみ対応。売却計算方式は数量または百分比を選ぶ必要があります</mark>）。実行回数を設定できます（デフォルト 1 回）

ウォレット同時取引を使う場合は、先に「`承認`」をクリックし、次に「`一括売却`」をクリックします。

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>価格押し下げモードのパラメータ設定</p></figcaption></figure>

#### 出来高生成モード：

* **購入確率：**&#x5165;力すると売却確率が自動計算されます（購入確率 40% なら売却確率 60%）
* **購入計算方式：**&#x91D1;額、数量（両側に同じ数値を入れると固定値）
* **売却計算方式：**&#x767E;分比、金額、数量（両側に同じ数値を入れると固定値）
* **時間間隔：**&#x9ED8;認 8〜15 秒。変更可能
* **最低価格：**&#x5B9F;行中に現在価格が最低価格を下回ると停止。デフォルト 0（任意）
* **最高価格：**&#x5B9F;行中に現在価格が最高価格を上回ると停止。デフォルト無限大（任意）
* **スリッページ：**&#x5FC5;須。必要に応じて設定
* **詳細設定：**&#x4EFB;意
* **ウォレットの使い方：**&#x9806;序、ランダム
* **gasLimit**_**gasPrice**_**ウォレット同時取引：**&#x8907;数ウォレットで同時に売買（<mark style="color:purple;">出来高生成モードは非対応</mark>）。実行回数を設定できます（デフォルト 1 回）

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>出来高生成モードのパラメータ設定</p></figcaption></figure>

#### 高値売り・安値買いモード：

* **購入計算方式：**&#x91D1;額、数量（両側に同じ数値を入れると固定値）
* **売却計算方式：**&#x767E;分比、金額、数量（両側に同じ数値を入れると固定値）
* **時間間隔：**&#x9ED8;認 8〜15 秒。変更可能
* **最低価格：**&#x3042;る価格を下回ると仕込み買いを開始。時価総額管理の価格下支えに使います
* **最高価格：**&#x3042;る価格を上回ると売却を開始。時価総額管理の上限価格に使います
* **スリッページ：**&#x5FC5;須。必要に応じて設定
* **詳細設定：**&#x4EFB;意
* **ウォレットの使い方：**&#x9806;序、ランダム
* **gasLimit**_**gasPrice**_**ウォレット同時取引：**&#x8907;数ウォレットで同時に売買（<mark style="color:purple;">高値売り・安値買いモードは非対応</mark>）。実行回数を設定できます（デフォルト 1 回）

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>高値売り・安値買いモードのパラメータ設定</p></figcaption></figure>

### 4. ウォレットをインポート

「`ウォレットをインポート`」をクリックし、ウォレットの秘密鍵を入力して「`インポート`」をクリックします。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>ウォレットをインポート</p></figcaption></figure>

インポートに成功すると、下にウォレット残高、基軸トークン残高、トークン残高が表示されます。表示されない場合は「更新」をクリックして最新の残高を取得します。<mark style="color:purple;">残高不足による取引失敗を避けるため、取引前に毎回更新することをおすすめします。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>ウォレットのインポート成功</p></figcaption></figure>

### 5. 取引を開始

「`開始`」をクリックして取引を開始します。目標価格を設定していない、またはウォレット同時取引をオンにしていない場合は、手動で「`停止`」をクリックして取引を止める必要があります。取引に成功するとハッシュが表示され、クリックすると該当するブロックチェーンエクスプローラーで取引内容を確認できます。

#### 価格押し上げモード：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>価格押し上げモードの取引ログ</p></figcaption></figure>

「`更新`」をクリックすると、購入に成功したか確認できます。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>価格押し上げモードの取引結果</p></figcaption></figure>

#### 価格押し下げモード：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>価格押し下げモードの取引ログ</p></figcaption></figure>

「`更新`」をクリックすると、売却に成功したか確認できます。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>価格押し下げモードの取引結果</p></figcaption></figure>

#### 出来高生成モード：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>出来高生成モードの取引ログ</p></figcaption></figure>

「`更新`」をクリックすると、取引に成功したか確認できます。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>出来高生成モードの取引結果</p></figcaption></figure>

#### 高値売り・安値買いモード：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>高値売り・安値買いモードの取引ログ</p></figcaption></figure>

「`更新`」をクリックすると、取引に成功したか確認できます。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>高値売り・安値買いモードの取引結果</p></figcaption></figure>

### 6. その他の機能

#### ウォレット生成：

「`ウォレット生成`」をクリックし、生成数を入力して「`確定`」をクリックします。<mark style="color:purple;">注意：ウォレットを生成すると既存のウォレットが上書きされ、復元できません。既存ウォレットの秘密鍵は必ず保存してください。</mark><mark style="color:purple;background-color:purple;">無料で利用できます。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>ウォレット生成</p></figcaption></figure>

生成に成功したら「`秘密鍵をエクスポート`」をクリックします。<mark style="color:purple;">不要な損失を避けるため、ウォレット情報が完全にダウンロードされたか必ず確認してください。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>秘密鍵をエクスポート</p></figcaption></figure>

#### 送金：

該当トークン横の`送金`ボタンをクリックすると、接続ウォレット内のトークンを各ウォレットへ送れます。<mark style="color:purple;">送金ごとに 0.02 BNB の費用が接続ウォレットから支払われ、メンバーは半額です。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>一括送金</p></figcaption></figure>

送金に成功すると成功通知が表示され、「`更新`」をクリックして送金状況を確認することもできます。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>一括送金の成功</p></figcaption></figure>

#### 単一ウォレット売却：

該当ウォレット横の`売却`ボタンをクリックすると、そのウォレット内の全トークンを個別に売却できます。<mark style="color:purple;">費用は価格押し下げモードと同じで、</mark><mark style="color:purple;background-color:purple;">メンバーは無料です。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>単一ウォレット売却</p></figcaption></figure>

#### 一括清算：

「`一括清算`」をクリックすると、すべてのウォレット内のトークンを売却できます。<mark style="color:purple;">費用は価格押し下げモードと同じで、</mark><mark style="color:purple;background-color:purple;">メンバーは無料です。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>一括清算</p></figcaption></figure>

#### 回収：

該当トークン横の回収ボタンをクリックすると、すべてのウォレット内のトークンを指定ウォレットへ回収できます。<mark style="color:purple;background-color:purple;">無料で利用できます。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>一括回収</p></figcaption></figure>

## よくある質問

### Q: 一括購入・売却するウォレットは、サンドイッチやボットと判定されますか？

**A:** 判定されません。サンドイッチやボットはブロック先取りの原理を利用するため簡単に判別できますが、時価総額管理システムの売買はすべて通常の取引で、ボットとは判定されません。

### Q: プラットフォームは秘密鍵を取得しますか？

**A:** 絶対にありません。秘密鍵はプラットフォームに保存されず、すべての操作はフロントエンドで実行されます。安心してご利用ください。

### Q: 最大でいくつのウォレットをインポートできますか？

**A:** 操作の安定性とスムーズさを確保するため、一度にインポートするウォレットは 100 個未満を推奨します。

### Q: チェーンごとの送金費用（メンバーは半額）は？

**A:** チェーンごとに異なり、画面表示が基準です。

* Ethereum: 0.002 ETH
* BSC: 0.02 BNB
* Arbitrum: 0.002 ETH
* Base: 0.002 BSAE
* Polygon: 0 POL
* X Layer: 0.05 OKB
* Robinhood: 0.002 ETH

### Q: チェーンごとの非メンバー費用は？

**A:** チェーンごとに異なり、画面表示が基準です。

* Ethereum: 0.00003 ETH
* BSC: 0.0001 BNB
* Arbitrum: 0.00003 ETH
* Base: 0.00003 BSAE
* Polygon: 0.2 POL
* X Layer: 0.001 OKB
* Robinhood: 0.00003 ETH

### Q: よくあるエラーは？

* ガスはあるが基軸トークンが不足

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* 基軸トークンは足りるがガスが不足

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* ガスも基軸トークンも不足

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

### GTokenTool へのリンク <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
