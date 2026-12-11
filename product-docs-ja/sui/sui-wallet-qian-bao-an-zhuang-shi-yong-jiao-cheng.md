---
description: Sui Wallet（現名称 Slush）のインストールと使い方：拡張機能とモバイル。
---

# Sui Wallet のインストールと使い方

Sui Wallet は Sui 公式ウォレットで、現在は **Slush** に改名され、ブラウザ拡張とモバイルアプリに対応します。SUI と各種 Sui トークンを管理し、DApp に接続でき、メインネット、テストネット、開発ネットを切り替えられます。

この記事では公式拡張とモバイルを例にインストールの流れを説明します。他の拡張ウォレットを使う場合は、Suiet が 2026 年 11 月にサービスを終了したため推奨しません。

## 動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備

1. Chrome または Chromium 系ブラウザ、または Android 端末の Google Play。
2. Chrome ウェブストアまたは Google Play に正常にアクセスできるネットワーク環境。
3. ニーモニックをオフラインでバックアップする準備。パスワードはウォレットのロック解除、ニーモニックはウォレットの復元に使い、どちらも適切に保存します。

## 操作手順

### 1. 公式ウォレット拡張をインストール

Chrome ウェブストアを開き、`Sui Wallet` または `Slush` を検索し、公式版を選んで「Chrome に追加」をクリックします。

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

インストール後、ブラウザ右上の拡張バーからウォレットを開きます。

<figure><img src="../.gitbook/assets/en-sui4-slush-welcome.png" alt="Slush ウォレットのウェルカムページ"><figcaption><p>Slush（旧 Sui Wallet）のウェルカムページ</p></figcaption></figure>

### 2. アカウントを作成またはインポート

`Get started` をクリックすると、電話番号 / メールでログインするか、`Skip` でスキップしてアカウント作成方法の選択へ進めます。

* **Social login**：Google、Apple、Facebook、Twitch でログイン。
* **Passphrase**：12 語のリカバリーフレーズを作成またはインポート（推奨。ウォレットを自分で管理）。
* **Private key**：秘密鍵で既存アカウントをインポート。
* **Ledger**：ハードウェアウォレットを接続。

<figure><img src="../.gitbook/assets/en-sui4-slush-choose-account.png" alt="アカウント作成方法を選択"><figcaption><p>アカウント作成方法：ソーシャルログイン / 12 語フレーズ / 秘密鍵 / Ledger</p></figcaption></figure>

### 3. ニーモニックをバックアップしてパスワードを設定

`Passphrase → Create` を選ぶと、ウォレットが 12 単語のリカバリーフレーズを生成します。順番どおりにオフラインの場所へ書き写し、スクリーンショットを撮ったりチャットツールへ送ったりしないでください。保存を確認したら `I saved my passphrase` にチェックし、`Next` をクリックします。

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="12 語のリカバリーフレーズを保存"><figcaption><p>12 語のリカバリーフレーズを保存（示意図、単語はマスク済み）</p></figcaption></figure>

続いてウォレットのパスワードを設定します。パスワードはウォレットのロック解除と取引確認に使い、ニーモニックの代わりにウォレットを復元することはできません。

### 4. ウォレットのメイン画面

作成後、ウォレットのホームに入ります。左側は `Home / Earn / Activity / Apps / Profile`、左下に現在のアドレスが表示され、コピーアイコンをクリックすると完全なアドレスをコピーできます。

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Slush ウォレットのホーム"><figcaption><p>ウォレットのメイン画面（示意図は Devnet 環境）</p></figcaption></figure>

### 5. ネットワークを切り替え（開発者向け）

左下の `Profile` → `Network` をクリックすると、`Mainnet / Testnet / Devnet` を切り替えられます。

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="ネットワークを切り替え"><figcaption><p>Profile → Network でメインネット / テストネット / 開発ネットを切り替え</p></figcaption></figure>

* 実際の発行と取引には `Mainnet` を使ってください。
* テストネット / 開発ネットのテスト SUI は Sui 公式フォーセットから取得できます：[https://faucet.sui.io/](https://faucet.sui.io/)。

### 6. モバイルを使う

公式ウォレットは全面的に **Slush**（旧 Sui Wallet）へ改名されました。

* Android は Google Play で「Slush」を検索してダウンロード。iOS は App Store で「Slush」を検索。
* 旧 Sui Wallet は **2026 年 2 月 17 日** にサポート終了予定です。新しい Slush を使ってください。
* モバイルのアカウント作成手順は拡張と同じです。「Passphrase」で 12 語アカウントを作成またはインポート（ソーシャルログイン / 秘密鍵インポートも可）、ニーモニックを保存してパスワードを設定します。
* 開発者は「Profile → Network」でメインネット / テストネット / 開発ネットを切り替えます。テスト SUI は Sui 公式フォーセットから：[https://faucet.sui.io/](https://faucet.sui.io/)。

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-welcome.png" alt="Slush モバイルのウェルカムページ"><figcaption><p>Slush モバイル：ウェルカムページ</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-create.png" alt="Slush モバイルでアカウント作成"><figcaption><p>Slush モバイル：アカウント作成方法を選択</p></figcaption></figure>

## 結果と注意点

* パスワードとニーモニックはどちらも安全に保存してください。パスワードはロック解除用、ニーモニックは復元用で、紛失すると復元できません。
* 拡張のインストール後、GTokenTool のページに戻って「ウォレットを接続」をクリックし、Sui Wallet（Slush）を選べば接続できます。
* テストネットの SUI に実際の価値はありません。メインネットの発行と取引には実際の SUI が必要です。
* 公式ウォレットは Slush に改名済みで、インストール時に `Sui Wallet` または `Slush` を検索できます。
* 信頼できる端末で操作し、シークレットウィンドウや公共のパソコンでウォレットを作成しないでください。

## よくある質問

### Q: Sui Wallet と Slush の関係は？

**A:** 同じ公式ウォレットで、Slush は新しいブランド名です。拡張もモバイルも同じチームが保守しています。

### Q: Suiet ウォレットはまだ使えますか？

**A:** 使えません。Suiet は 2026 年 11 月 14 日にサービスを終了し、Chrome 拡張も公開終了しました。Sui Wallet（Slush）または他の Sui 対応ウォレットを使ってください。

### Q: フォーセットで取得した SUI は使えますか？

**A:** Testnet / Devnet でのみ使え、実際の価値はありません。メインネットの発行には実際の SUI が必要です。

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
