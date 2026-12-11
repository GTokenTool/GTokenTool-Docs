---
description: GoDaddy でドメインを購入し、IDO サイトへ解決します
---

# ドメイン解決

この記事は 2 部構成です。まず GoDaddy でドメインを購入し、次にドメインを GTokenTool の IDO サイトへ解決し、最後に IDO コンソールでドメインをバインドします。

## 準備

1. GoDaddy アカウントと利用可能な支払い方法。
2. 作成済みの IDO プロジェクト（コンソールで「ドメイン設定」を開けること）。
3. 決めておいたドメイン。例 `あなたのブランド.com`。

## 一、GoDaddy でドメインを購入

### 1. GoDaddy 公式サイトを開き、アカウント登録

[GoDaddy 公式サイトへ](https://www.godaddy.com/)

### 2. 最下部までスクロールし、支払い方法を選択

<figure><img src="../.gitbook/assets/image (384).png" alt=""><figcaption><p>支払い方法を選択</p></figcaption></figure>

### 3. 希望のドメインを選び、カートへ追加

<figure><img src="../.gitbook/assets/image (383).png" alt=""><figcaption><p>ドメインを選択</p></figcaption></figure>

### 4. 「続行」をクリックしてカートへ

<figure><img src="../.gitbook/assets/image (385).png" alt=""><figcaption><p>カートへ</p></figcaption></figure>

### 5. 「支払いの準備ができました」をクリック

<figure><img src="../.gitbook/assets/image (388).png" alt=""><figcaption><p>支払い準備</p></figcaption></figure>

### 6. 支払いを完了

ページの案内に従って支払いを完了すると、ドメインが「マイプロダクト」に表示されます。

## 二、ドメインを IDO サイトへ解決

### 1. 「マイプロダクト」ページを開く

[マイプロダクトページへ](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src="../.gitbook/assets/image (389).png" alt=""><figcaption><p>マイプロダクト</p></figcaption></figure>

### 2. 購入したドメインを選び、DNS をクリック

<figure><img src="../.gitbook/assets/image (390).png" alt=""><figcaption><p>DNS 設定へ</p></figcaption></figure>

### 3. 「新しいレコードを追加」をクリック

<figure><img src="../.gitbook/assets/image (391).png" alt=""><figcaption><p>新しいレコードを追加</p></figcaption></figure>

### 4. 図に従ってレコードを入力し、保存

* タイプ：`CNAME`
* 名前：`ido`
* 値：`dns.gtokentool.com`

<figure><img src="../.gitbook/assets/image (393).png" alt=""><figcaption><p>CNAME レコードを入力</p></figcaption></figure>

### 5. IDO コンソールでドメインをバインド

IDO コンソールの「ドメイン設定」を開き、`ido.あなたのドメイン`（例 `ido.example.com`）を入力して確定します。

<figure><img src="../.gitbook/assets/image (394).png" alt=""><figcaption><p>コンソールでドメインをバインド</p></figcaption></figure>

### 6. 解決の反映を待つ

新しく買ったドメインは約 1 時間かかる場合があり、通常は 10 分程度です。反映後に `ido.あなたのドメイン` を開くと IDO サイトへアクセスできます。

## 結果と注意点

* 解決レコードのタイプは `CNAME` を使い、A レコードにしないでください。値は固定で `dns.gtokentool.com` です。
* レコード名は `ido` だけを入力し、ドメインの接尾辞を付けません。コンソールでバインドするのは完全なアドレス `ido.あなたのドメイン` です。
* 新しいドメインの解決には時間がかかり、10 分〜1 時間は正常です。その間開けないからといってレコードを何度も変更しないでください。
* 1 時間を超えても開けない場合は、まず CNAME が保存されたか確認し、公式 Telegram グループへフィードバックしてください。

## よくある質問

### Q: ドメイン解決はどれくらいで反映されますか？

**A:** 通常 10 分程度、新規ドメインは最大 1 時間かかる場合があります。

### Q: CNAME の値には何を入れますか？

**A:** 固定で `dns.gtokentool.com`、レコード名は `ido` です。

### Q: バインド後も開けないのはなぜ？

**A:** DNS の反映を待ち、コンソールで `ido.あなたのドメイン` をバインドしているか、CNAME が他のレコードに上書きされていないか確認してください。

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
