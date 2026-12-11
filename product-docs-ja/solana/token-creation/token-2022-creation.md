---
description: コードを書かずに、送金手数料付きの Token-2022 トークンを作成。手数料率、上限、出金アドレスをカスタマイズできます。
---

# Solana SPL Token 2022 手数料トークンの作成

Token-2022 は Solana の次世代トークン標準です。通常の SPL トークンと異なり、コントラクト層で「送金手数料」を設定できます。トークンを送金するたびに、設定した率で手数料が自動的に差し引かれ、後から出金アドレスで引き出せます。プロジェクトの配当、買い戻し、マーケティングなどに使えます。GTokenTool はこれらの設定をビジュアルなフォームにし、コードを書く必要はありません。

手数料なしの通常トークンだけが必要な場合は [Solana ワンクリック発行](token-creation.md)、手数料の引き出し方は [Solana SPL Token 2022 手数料の抽出](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md) を参照してください。

## 動画チュートリアル

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## 準備

1. パソコンまたはスマートフォン。
2. Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
3. プラットフォームのサービス料は 0.05 SOL です。アカウントのレント、ネットワーク費などの諸費用を含めると、実際には 0.05 SOL より多く、約 0.07 SOL が必要になる場合があります。具体的な金額は送信前にページに表示されます。
4. ネットワークが安定するよう VPN / 加速サービスを用意してください。

## 操作手順

### 1. Phantom ウォレットを接続

発行ページを開きます：[https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

「ウォレットを接続」をクリックし、ウォレットで接続を確認して、ネットワークノードで **Main**（メインネット）を選択します。下図はテストネットでの例です。実際の作成では Main を選んでください。

<figure><img src="../../.gitbook/assets/en-soltok-connect-modal.png" alt=""><figcaption><p>ウォレットを選択してメインネットに接続</p></figcaption></figure>

### 2. トークンモードを選び、トークン情報と手数料を設定

まず「トークンモード」で「手数料トークン」を選び、トークンの基本情報を入力します。

<figure><img src="../../.gitbook/assets/en-soltok-fee-basic-info.png" alt=""><figcaption><p>トークン情報を入力</p></figcaption></figure>

**トークン名**：トークンの名称（例 GTOKENTOOL）。英語、中国語、または混在に対応し、最大 32 文字です。

**シンボル**：トークンの略称（例 GTOKEN）。英語、中国語、または混在に対応し、最大 10 文字です。

**トークン精度**：トークンの小数桁数。デフォルトは 9 です。精度が総供給量の上限を決めます。

**総供給量**：トークンの発行総量。精度 9 では 100 億、精度 8 では 1,000 億、以降も同様です。

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>パラメータの参考例</p></figcaption></figure>

**概要（任意）**：トークンの概要。

**ロゴ**：ウォレットなどに表示されるトークン画像。2 MB 以下です。

続いて手数料関連の設定を入力します。

<figure><img src="../../.gitbook/assets/en-soltok-fee-rate.png" alt=""><figcaption><p>送金手数料率の設定</p></figcaption></figure>

**送金手数料率**：取引または送金ごとに徴収する手数料の割合（%）。

**最高手数料**：1 回の送金または取引で徴収する手数料の上限。未入力の場合は供給量が上限になります。

**所有権アドレス**：このトークンの全権限を管理するアドレス。デフォルトは接続中のウォレットアドレスです。

**出金ウォレットアドレス**：トークンで発生した手数料を引き出せるアドレス。デフォルトは接続中のウォレットアドレスです。

### 3. 連絡先を追加（任意）

プロジェクトの SNS リンクを表示する場合は「`連絡先を追加`」をオンにし、必要な項目を入力します。

<figure><img src="../../.gitbook/assets/en-soltok-fee-rate-off.png" alt=""><figcaption><p>連絡先を追加</p></figcaption></figure>

**公式サイト**：プロジェクトの公式サイトリンク。

**Telegram**：Telegram リンク。

**X（Twitter）**：X のリンク。

**Discord**：Discord リンク。

### 4. 詳細設定（任意）

{% hint style="warning" %}
以下の詳細機能を理解していない場合は、入力・変更せずデフォルトのままにしてください。
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltok-fee-advanced-settings.png" alt=""><figcaption><p>詳細設定</p></figcaption></figure>

**権限委任**：トークン権限を別のアドレスへ委任します。委任されたアドレスは任意の数量のトークンをバーンまたは移転できます。

**利息率 %（0.00 - 100）**：トークンに利率を設定し、債券などの現実資産を模して、保有期間中に利息を得られるようにします。先に取引手数料率を設定する必要があります。

**送金不可（ソウルバウンドトークン）**：デフォルトはオフです。オンにするとトークンを他のアドレスへ譲渡できなくなり、実績証明などのプロジェクトでよく使われます。

### 5. 詳細オプション：バニティコントラクトと権限設定（任意）

**バニティコントラクト**：トークンのコントラクトアドレスの見た目をカスタマイズしたい場合、バニティコントラクト機能でアドレスを生成し、それを使ってトークンを作成できます。

<figure><img src="../../.gitbook/assets/en-soltok-vanity-panel.png" alt=""><figcaption><p>バニティコントラクトの生成</p></figcaption></figure>

**権限設定**：作成時に以下の権限を放棄するか決めます。

* **更新権限を放棄**：放棄後はトークンのメタデータ（名称、シンボル、ロゴなど）を変更できなくなります。
* **凍結権限を放棄**：放棄後は保有者ウォレット内のトークンを凍結できなくなります。
* **追加発行権限を放棄**：放棄後は新しいトークンをミントできず、総供給量が固定されます。追加発行権限の放棄は、投資家の安心につながることが多いです。

<figure><img src="../../.gitbook/assets/en-soltok-fee-authority.png" alt=""><figcaption><p>権限設定</p></figcaption></figure>

### 6. 「確定」をクリックしてトークンを作成

すべての情報を確認し、「`確定`」をクリックします。ウォレットに取引確認が表示されるので、「`Confirm`」をクリックして費用を支払えば作成完了です。

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>ウォレットで確認</p></figcaption></figure>

### 7. トークンを確認

作成に成功すると、ダイアログにトークンアドレスと取引ハッシュが表示されるので、コピーして保存してください。

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>コントラクトアドレスとハッシュの表示</p></figcaption></figure>

Solana のブロックエクスプローラー [https://solscan.io](https://solscan.io) でそのアドレスを検索し、トークン情報を確認することもできます。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>ブロックエクスプローラーでのトークン情報</p></figcaption></figure>

## 結果と注意点

* ページにトークンアドレスが表示され、Solscan でそのトークンを確認できれば作成完了です。
* 送金で発生した手数料は自動では着金せず、出金ウォレットアドレスから引き出す必要があります。方法は [Solana SPL Token 2022 手数料の抽出](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md) を参照してください。
* 更新・凍結・追加発行の権限は、放棄後に復元できません。作成前にしっかり検討してください。
* 不明な点があれば公式 Telegram グループへ：[https://t.me/gtokentool](https://t.me/gtokentool)

## よくある質問

### Q: Solana の発行にコントラクトのソース公開は必要ですか？

**A:** 不要です。Solana のトークンは公式に公開されたコントラクトから作成されるアカウントで、すべての SPL トークンが同じコントラクトを使います。

### Q: 発行後にウォレットで不明なトークンと表示されたり、ロゴが出ないのはなぜですか？

**A:** Phantom ウォレットの情報は遅延することがあり、ロゴやトークン名が表示されるまで時間がかかります。まず Solana のエクスプローラーでトークンアドレスを検索して確認してください。

### Q: ロゴのアップロードに料金はかかりますか？

**A:** かかりません。プラットフォームは IPFS に保存し、アップロードは無料です。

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
