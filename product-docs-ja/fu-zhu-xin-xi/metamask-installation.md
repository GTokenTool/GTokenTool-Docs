---
description: 公式サイトから MetaMask をインストールし、ウォレットの作成またはインポート、ニーモニックのバックアップ、BNB Chain ネットワークの追加を行います。
---

# MetaMask のインストール

MetaMask はブラウザ拡張ウォレットで、Chrome、Edge、Brave、Firefox に対応し、モバイルアプリもあります。秘密鍵とニーモニックはあなたの端末にのみ保存され、GTokenTool が代わりに保管することはできませんし、行いません。

この記事ではデスクトップブラウザで最初からインストールし、完了後に **BNB Chain** ネットワークを追加します。モバイルアプリの注意点は末尾にまとめています。

## 動画チュートリアル

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## 準備

1. パソコン 1 台と、Chrome、Edge、Brave、Firefox のいずれかのブラウザ。
2. 10 分程度の時間と、ニーモニックを**オフライン**で記録する場所（紙とペンで十分です）。
3. 今後のオンチェーン操作のガス代用に少量の BNB（ウォレットのインストール自体は無料です）。

{% hint style="warning" %}
公式サイト `metamask.io` またはブラウザの公式アプリストアからのみインストールしてください。検索結果に同名の偽拡張が混ざる場合があるため、インストール前に発行者が **metamask.io** であることを確認してください。
{% endhint %}

## 操作手順

### 1. ブラウザ拡張をインストール

[MetaMask 公式ダウンロードページ](https://metamask.io/download/) を開き、お使いのブラウザを選択します。Chrome ウェブストアで **MetaMask** を直接検索してもかまいません。

キツネのアイコンと発行者 `metamask.io` を確認し、「Add to Chrome」→「拡張機能を追加」をクリックします。インストール後、ブラウザのツールバーにアイコンを固定しておくと次回から開きやすくなります。

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Chrome ウェブストアで MetaMask を検索し、発行者 metamask.io を確認</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>「Add to Chrome」で拡張機能をインストール</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>ブラウザのダイアログで「拡張機能を追加」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>インストール後に MetaMask アイコンをツールバーへ固定</p></figcaption></figure>

### 2. 新しいウォレットを作成、または既存ウォレットをインポート

初めて MetaMask を開いたら、以下を選択します。

* **新しいウォレットを作成**：まったく新しいウォレットを生成します。初めて使う場合に適しています。
* **ウォレットをインポート**：すでにニーモニックや秘密鍵がある場合に選びます。案内に従って 12 個のニーモニックを入力すると元のウォレットを復元できます。

新しいウォレットを作成する際は**ログインパスワード**を設定します。このパスワードは本機の MetaMask をロック解除するためのもので、ニーモニックでもオンチェーンのパスワードでもありません。忘れた場合もニーモニックで再インポートできます。

### 3. ニーモニックをバックアップ

ウォレット作成後、MetaMask は 12 個の英単語を表示します。これが**ニーモニック（Secret Recovery Phrase）**です。ウォレットの唯一の証明です。

* 順番どおりに紙へ書き、自分だけが取り出せる場所に保管します。
* スクリーンショットを撮ったり、クラウドストレージへ保存したり、チャットツールへ送ったりしないでください。
* この 12 語を入手した人は、ウォレット内の全資産を送金できます。
* 案内に従って単語を順にクリックして確認し、ウォレットのホームへ進みます。

{% hint style="danger" %}
ニーモニックを紛失すると、ウォレットと資産は復元できません。漏洩するとウォレットを他人に渡したのと同じです。GTokenTool のサポートがニーモニックや秘密鍵を求めることはありません。
{% endhint %}

### 4. BNB Chain ネットワークを追加

MetaMask はデフォルトで Ethereum ネットワークを表示します。ウォレット上部のネットワーク選択をクリックし、一覧から **Binance Smart Chain / BNB Chain** を探します。

* 「追加」と表示されている場合はクリックし、ウォレットのダイアログで「承認」をクリックします。
* すでに有効な場合は選択するだけです。

追加に成功したら BNB Chain に切り替えます。ウォレットアドレスは変わらず、残高の単位が BNB になります。

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>ウォレット上部のネットワーク選択をクリック</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>一覧から Binance Smart Chain を探して「追加」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>ウォレットのダイアログでネットワーク情報を確認して「承認」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Binance Smart Chain に切り替え</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>切り替え後もアドレスは変わらず、残高は BNB で表示</p></figcaption></figure>

{% hint style="info" %}
ネットワーク一覧に BNB Chain がない場合は、「カスタムネットワークを追加」をクリックして以下を入力します。

* ネットワーク名：BNB Chain
* RPC URL：`https://bsc-dataseed.binance.org/`
* チェーン ID：`56`
* 通貨シンボル：`BNB`
* ブロックエクスプローラー：`https://bscscan.com`

保存後にこのネットワークへ切り替えます。
{% endhint %}

### 5. モバイルアプリ（任意）

モバイルでは App Store または Google Play で **MetaMask** を検索し、提供元を確認します。公式ダウンロードページの QR コードからも取得できます。

モバイルと PC で同じウォレットを共用できます。モバイルで「ウォレットをインポート」を選び、同じ 12 個のニーモニックを入力すると同じアドレスと資産が表示されます。他人のスマートフォンや信頼できない端末でニーモニックをインポートしないでください。

## 結果と注意点

* ブラウザのツールバーにキツネのアイコンが表示され、ネットワークが **BNB Chain** に切り替わり、アドレスが `0x` で始まります。
* 取引所からこのアドレスへ BNB を出金する場合、ネットワークは **BNB Chain（BEP-20）** を選んでください。ネットワークを間違えると資産が届かない場合があります。
* ニーモニックはオフラインでのみ保存します。漏洩を疑ったら、すぐに新しいウォレットを作成して資産を移してください。
* ウォレットのインストールは無料で、オンチェーン操作にのみガス代として BNB が必要です。

## よくある質問

### Q: インストール後にキツネのアイコンが見つかりません。

**A:** ブラウザ右上の拡張機能アイコンをクリックし、一覧から MetaMask を探して横の固定ボタンをクリックします。`chrome://extensions` を開いて拡張機能が有効か確認することもできます。

### Q: ログインパスワードを忘れました。

**A:** ログインパスワードは本機のロック解除にのみ使います。MetaMask のログイン画面で「パスワードを忘れた場合」を選び、ニーモニックでウォレットを再インポートして新しいパスワードを設定してください。

### Q: ニーモニックを紛失しても復元できますか？

**A:** できません。ニーモニックはウォレットの唯一の証明で、MetaMask も GTokenTool も復元できません。作成時に必ずオフラインでバックアップしてください。

### Q: ウォレットに 0 BNB と表示されるのはなぜですか？

**A:** 新しいウォレットに残高がないのは正常です。取引所や別のウォレットから BNB を入金すると表示されます。送金時のネットワークは BNB Chain を選んでください。

### Q: BNB Chain は必ず追加する必要がありますか？

**A:** GTokenTool の BSC ツールを使う場合に必要です。新しい MetaMask では BNB Chain がネットワーク一覧に含まれている場合があり、選択するか「追加」をクリックするだけです。

### Q: PC とスマートフォンは同じウォレットですか？

**A:** 同じニーモニックでインポートすれば同じウォレット、同じアドレスです。インポートしなければ 2 つの独立したウォレットです。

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
