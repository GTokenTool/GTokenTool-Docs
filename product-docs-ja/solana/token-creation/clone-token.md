---
description: 既存トークンのコントラクトアドレスを入力すると情報を自動で読み取り、編集したうえで新しい独立トークンをワンクリック作成します。
---

# Solana トークンのクローン

GTokenTool のトークンクローンツールは、既存の Solana トークンのパラメータ（名称、シンボル、精度、総供給量、概要、ロゴなど）を読み取り、作成フォームへ自動入力します。そのうえで編集し、ワンクリックで新しいトークンを作成できます。コードを書く必要がなく、項目を手入力する際のミスも避けられます。

クローンされるのはまったく新しい独立トークンで、コントラクトアドレスは元のトークンと異なり、両者にオンチェーン上の関連はありません。同種のトークンを素早く発行したい、プロトタイプやテストを作りたいプロジェクトや開発者に向いています。

## 動画チュートリアル

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## 準備

1. パソコンまたはスマートフォン。
2. Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
3. プラットフォームのサービス料は 0.05 SOL です。アカウントのレント、ネットワーク費などの諸費用を含めると、実際には 0.05 SOL より多く、約 0.15 SOL が必要になる場合があります。具体的な金額は送信前にページに表示されます。
4. クローンするトークンのコントラクトアドレス（有効な Solana トークンアドレス）。
5. 安定したネットワーク接続。操作に失敗する場合は、より安定したネットワークに切り替えるか、VPN のグローバルモードを有効にしてください。

## 操作手順

### 1. ウォレットを接続

トークンクローンページを開きます：[https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

右上で言語を切り替えられます。**Main** ネットワークノードを選択し、「ウォレットを接続」をクリックしてウォレットで確認します。下図はテストネットでの例です。実際の操作では Main を選んでください。

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>ウォレットを接続してネットワークを選択</p></figcaption></figure>

### 2. クローンするトークンのコントラクトアドレスを入力

入力欄にクローン対象トークンのコントラクトアドレスを貼り付けます。

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>トークンアドレスを入力</p></figcaption></figure>

まだコントラクトアドレスが分からない場合は、第三者の相場サイトやオンチェーンで探せます。よく使うサイトでのコントラクトアドレスの位置は以下のとおりです。

AVE（[https://ave.ai](https://ave.ai)）：

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>AVE ページ</p></figcaption></figure>

Dexscreener（[https://dexscreener.com](https://dexscreener.com)）：

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Dexscreener ページ</p></figcaption></figure>

GMGN（[https://gmgn.ai](https://gmgn.ai)）：

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>GMGN ページ</p></figcaption></figure>

PUMP（[https://pump.fun](https://pump.fun)）：

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>PUMP ページ</p></figcaption></figure>

### 3. 読み取ったトークン情報を確認

アドレスを入力すると、元トークンの情報を読み取り、トークン名、シンボル、精度、総供給量、概要、ロゴをフォームへ自動入力します。読み取り結果を確認し、目的のトークンであることを確かめてください。

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>トークン情報を確認</p></figcaption></figure>

### 4. クローン情報と権限設定を編集

必要に応じて各情報を変更します。たとえばトークン名を変える、新しいロゴをアップロードする（推奨サイズ 1000×1000 ピクセル、png・jpg・gif 対応。アップロードできない場合はネットワークを切り替え）などです。変更不要な項目はそのままでかまいません。

続いて権限設定で、更新・凍結・追加発行などの権限を放棄するか決めます。各権限の意味は通常の発行と同じで、[Solana ワンクリック発行](token-creation.md) の「詳細オプション」を参照してください。

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>トークン情報を編集</p></figcaption></figure>

### 5. 送信してクローン完了

情報に間違いがないことを確認して送信します。ウォレットに取引確認が表示されたら「`Confirm`」をクリックします。完了すると、新しいトークンのアドレスがダイアログに表示されます。

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>ウォレットで確認</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>トークンのコントラクトアドレスの表示</p></figcaption></figure>

## 結果と注意点

* ダイアログに新しいトークンアドレスが表示され、「トークン管理」ページで見つけられればクローン完了です。
* 新しいトークンのコントラクトアドレスは元のトークンと異なり、完全に独立したトークンです。
* 権限は放棄後に復元できません。送信前に権限設定を確認してください。

## よくある質問

### Q: クローンしたトークンのコントラクトアドレス（CA）は同じですか？

**A:** 同じではありません。Solana では各トークンのコントラクトアドレス（Mint Address）が特定のキーペアから生成され、一意です。メタデータが完全に同じでも、クローンした新しいトークンは新しいコントラクトアドレスを持ち、独立したプロジェクトとして、元トークンとオンチェーン上の資産関連はありません。

### Q: クローンにはいくらかかりますか？

**A:** 料金は通常のトークン作成と同じで、プラットフォームのサービス料は 0.05 SOL です。別途 Solana のネットワーク費とアカウントレントがかかるため、実際には 0.05 SOL より多く必要になります。具体的な金額は送信前にページに表示されます。

### Q: Token-2022 のトークンをクローンできますか？

**A:** できます。クローンツールは主に SPL トークンのメタデータをコピーし、Token-2022 トークンにも対応しています。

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
