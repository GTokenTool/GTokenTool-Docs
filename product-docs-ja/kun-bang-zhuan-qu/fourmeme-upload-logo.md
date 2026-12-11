---
description: Four.meme など公開アクセス可能な場所にロゴをアップロードして static リンクを取得し、GTokenTool Four 専用エリアに入力します。
---

# FOURMEME のロゴアップロード

GTokenTool の Four 専用エリアは画像を保存しません。ロゴは先に Four.meme（または他の公開アクセス可能な画像ホスティング）へアップロードし、`https://static.four.meme/...` のような画像リンクを取得してから、Four 専用エリアの Logo URL に入力します。

## 準備

1. ロゴ画像：JPG / PNG / GIF / SVG、1 MB 以下を推奨。
2. Four.meme の作成ページを開けるブラウザ。
3. BSC ウォレット（[MetaMask のインストール手順](../fu-zhu-xin-xi/metamask-installation)）。
4. GTokenTool Four 専用エリア：[https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle)。

## 操作手順

### 1. Four.meme で画像をアップロードし、static リンクをコピー

Four.meme の作成ページを開いてロゴをアップロードし、F12 でブラウザの開発者ツールを開き、Network パネルで `static.four.meme` を絞り込み、アップロード後に返された画像アドレスをコピーします。

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Four.meme で画像をアップロードし、Network パネルから static.four.meme のリンクを探す</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>画像リンクをコピー</p></figcaption></figure>

Four.meme のページは改版される場合があります。シークレットウィンドウで直接開ける画像リンクが取得できれば問題ありません。

### 2. リンクを Four 専用エリアに貼り付けて作成を続ける

[Four 専用エリア](https://www.gtokentool.com/bundle) を開き、「トークン情報 → Logo URL」の「画像リンクを貼り付け」欄にリンクを貼り付けます。

左側のプレビュー画像が正常に表示されることを確認し、トークン名、シンボル、説明を入力して、[FOUR でトークン作成とバンドル購入](four-create-and-buy.md) に従って作成を完了します。

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>static.four.meme の画像リンクを Four 専用エリアの Logo URL に貼り付け</p></figcaption></figure>

## 結果と注意点

* 画像は Four.meme または選択した画像ホスティングに保存され、GTokenTool を経由しません。GTokenTool はリンクを作成パラメータに含めるだけです。
* リンクは公開アクセス可能な `https://` アドレスである必要があります。`blob:`、ローカルファイルパス、ログインが必要なリンクは使えません。
* `static.four.meme` のリンクが最も安定しています。他の画像ホスティングを使う場合は、シークレットウィンドウで直接開けることを先に確認してください。
* 画像は 1 MB 以下を推奨します。対応形式は JPG / PNG / GIF / SVG です。
* 提出前にもう一度プレビューを確認してください。作成後のロゴ変更は Four.meme のルールに制限される場合があります。

## よくある質問

### Q: ロゴはどこでアップロードしますか？

**A:** Four.meme の作成ページでアップロードし、本文の手順 1 で `static.four.meme` リンクを取得します。他の公開画像ホスティングにアップロードし、直接開ける画像リンクを取得してもかまいません。

### Q: リンクはどの形式ですか？

**A:** `https://static.four.meme/...` を推奨します。他の `https://` 画像リンクも使えますが、公開アクセス可能である必要があります。

### Q: リンクを貼り付けてもプレビューが表示されません。

**A:** まず、リンクがシークレットウィンドウで直接開けること、`blob:` やローカルパスでないことを確認してください。開けない場合は再アップロードしてリンクをコピーし直します。

### Q: 画像サイズはどれくらいが適切ですか？

**A:** 1 MB 以下を推奨します。正方形の画像が最もきれいに表示されます。対応形式は JPG / PNG / GIF / SVG です。

### Q: 作成後にロゴを変更できますか？

**A:** Four.meme のルールと、トークンコントラクトがメタデータ更新を許可しているかによります。作成前にプレビューを確認し、作成後の変更を避けてください。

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
