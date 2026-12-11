---
description: OKLink エクスプローラーで X Layer トークンをオープンソース化
---

# X Layer トークンのソース公開検証

GTokenTool でトークンを作成した後、ソース公開の方法が分からない人が多くいます。このチュートリアルでは、X Layer（OK チェーン）のトークンをオープンソース検証する方法を説明します。

## オープンソースとは？ <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

オープンソースとは、トークンコントラクトのコードを完全に公開し、誰でもブロックエクスプローラーでコードを確認できるようにすることです。コードにバックドアがあるか一目で分かり、ユーザーの安心にもつながります。

## X Layer トークンのソース公開手順 <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### 1. トークン管理ページへ

まずトークン管理ページを開きます：[https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

ページに入ったら X Layer チェーンを選び、ウォレットを接続します。

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>ウォレットを接続して X Layer チェーンを選択</p></figcaption></figure>

### 2. トークンを選んでコンソールへ

### 3. 「ブロックエクスプローラーへ」をクリック

### 4. 「コントラクト」をクリック

### 5. 「コントラクトを検証」をクリック

### 6. 対応するパラメータを入力

**コントラクトアドレス：**トークンのコントラクトアドレスを入力。

**コンパイラ種別：**Solidity(SingleFile)

**コンパイラバージョン：**v0.8.6+commit.11564f7e

入力後、「`次へ`」をクリックします。

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>対応するパラメータを入力</p></figcaption></figure>

### 7. 対応するパラメータを選択

**最適化するか：**はい

**最適化：**200

**IR ベースか：**いいえ

**ライセンス種別：**MIT License (MIT)

**仮想マシンバージョン：**default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>対応するパラメータを選択</p></figcaption></figure>

### 8. ソースをコピー

コンソールページに戻り、「`ソースコードをコピー`」をクリックします。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>ソースコードをコピー</p></figcaption></figure>

コピーしたら、ソース公開ページへ貼り付けます。

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>コントラクトソースを貼り付け</p></figcaption></figure>

### 9. 「送信」をクリック

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>「送信」をクリック</p></figcaption></figure>

しばらく待つとオープンソース化が完了します。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>オープンソース化成功</p></figcaption></figure>

コントラクトアドレスをクリックし、「`コントラクト`」をクリックすると、コントラクトがオープンソース化されたことを確認できます。

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>コントラクトソースが検証済み</p></figcaption></figure>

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
