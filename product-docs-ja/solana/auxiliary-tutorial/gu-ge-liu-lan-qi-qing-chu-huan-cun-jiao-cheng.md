---
description: Chrome で特定サイトのサイトデータを削除し、GTokenTool やウォレット拡張のキャッシュ不具合を切り分けます。
---

# Google Chrome のキャッシュ削除

ページが真っ白、古い UI が表示される、ウォレット接続がおかしい場合は、まず **sol.gtokentool.com**（または該当サイト）のサイトデータを削除し、強制再読み込みしてください。ブラウザの履歴全体を消す必要はありません。

## 準備

1. Google Chrome を使用（Edge も手順はほぼ同じ）。
2. 削除するサイトのドメインを確認（例：`sol.gtokentool.com`）。
3. 削除前に未保存のフォーム内容があればバックアップします。拡張ウォレット自体のデータは通常「単一サイトのデータ」削除の影響を受けませんが、ウォレットのバックアップが済んでいることを確認してください。

## 操作手順

### 1. 設定 → プライバシーとセキュリティを開く

Chrome メニュー → **設定** → **プライバシーとセキュリティ**。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. サイト設定 / Cookie に入る

**サイト設定**（または「Cookie とサイトデータ」）を開きます。

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. 各サイトの権限とデータを表示

「各サイトの権限と端末に保存されたデータを表示」の一覧へ進みます。

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption></figcaption></figure>

### 4. 対象サイトを検索して削除

`gtokentool` または具体的なドメインを検索 → 該当サイトを開く → **データを削除** / クリア。

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption></figcaption></figure>

### 5. サイトに戻って強制再読み込み

GTokenTool を開き直し、`Ctrl+Shift+R`（macOS：`Cmd+Shift+R`）で強制再読み込みしてから、ウォレット接続を再試行します。

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption></figcaption></figure>

## 結果と注意点

* アドレスバーの鍵アイコン → サイト設定 → データ削除からも操作できます。経路は Chrome のバージョンで多少異なります。
* 問題がウォレット拡張側にある場合は、`chrome://extensions` で Phantom が有効かつ公式拡張であることを確認してください。必要なら該当サイトの承認だけをリセットし、むやみに「ウォレットをリセット」しないでください。

## よくある質問

### Q: キャッシュを消すとニーモニックは失われますか？

**A:** サイトの Cookie / ローカルストレージの削除は通常、Phantom 拡張内のウォレットを削除しません。ニーモニックはオフラインのバックアップが基準です。ブラウザ同期を使っていた場合は、同期のリスクを別途評価してください。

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
