---
description: カスタムの接頭辞・接尾辞を持つ Solana バニティアドレスをローカル生成。サービス料はかかりません。
---

# Solana バニティウォレットの生成

GTokenTool の**バニティアドレス生成**ツールは、ローカルで衝突探索を行い、指定した接頭辞や接尾辞を持つ Solana アドレスを生成します。大文字小文字の区別とスレッド数を設定でき、ブランドの受取アドレスや識別しやすい表示アドレスに向いています。

プラットフォームのサービス料は**無料**です。文字セットは Base58（全 58 文字）で、`0`、`O`、`I`、`l` は**含まれません**。

## 動画チュートリアル

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## 準備

1. パソコン（デスクトップブラウザ推奨。スレッド数が高いほど多くの演算資源を使います）。
2. 任意：生成した秘密鍵を後でインポートする Solana ウォレット（[Phantom ウォレットのインストール](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
3. このツールは**ウォレット接続不要**です。ネットワークは **Solana Mainnet** を選択すればかまいません。
4. 接頭辞 / 接尾辞は短めの桁数にすることをおすすめします。桁数が長いほど所要時間は指数関数的に増えます。

## 操作手順

### 1. バニティ生成ページを開く

開きます：[https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

右上が中国語と **Solana Mainnet** であることを確認します。

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="バニティアドレス生成ページ"><figcaption><p>バニティアドレス生成（Base58、58 文字）</p></figcaption></figure>

### 2. 接頭辞、接尾辞、オプションを入力

* **バニティ接頭辞** / **バニティ接尾辞**：必要に応じて入力。片方だけでも、両方でもかまいません（両方の場合は前後両方が一致する必要があります）。
* **大文字小文字を区別**：デフォルトは「いいえ」。正確な大文字小文字が必要な場合は「はい」に切り替えます。
* **スレッド数**：1 / 4 / 8 / 16 から選択、デフォルトは 1。マシン性能が許せば増やして探索を速められます。

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="接頭辞と接尾辞"><figcaption><p>バニティ接頭辞と接尾辞を入力</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="大文字小文字の区別をオン"><figcaption><p>「大文字小文字を区別」を「はい」に設定</p></figcaption></figure>

{% hint style="warning" %}
Base58 で使用できない文字（`0`、`O`、`I`、`l`）を使わないでください。カスタム桁数が長すぎると、長時間見つからない場合があります。
{% endhint %}

### 3. 生成して秘密鍵を保存

「生成」をクリックすると、生成数、速度、難易度、推定時間が表示されます。見つかったら**すぐに秘密鍵を保存**し、その後 Phantom などのウォレットへインポートします。中止する場合は「停止」をクリックします。

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="生成と停止"><figcaption><p>スレッド数と「生成 / 停止」</p></figcaption></figure>

{% hint style="danger" %}
秘密鍵は資産の制御権と同じです。オフラインでバックアップし、スクリーンショットをチャットツールへ送らないでください。紛失すると復元できません。バニティアドレスは目立ちやすいため、なおさら厳重に管理してください。
{% endhint %}

## 結果と注意事項

* 見つかると目的のアドレスと秘密鍵が表示され、生成成功です。
* サービス料は無料です。ウォレットへインポートした後のオンチェーン操作には、ご自身で SOL を用意する必要があります。
* 基礎的な安全性は通常のウォレットと同じですが、バニティアドレスはフィッシングやソーシャルエンジニアリングの標的になりやすくなります。

## よくある質問

### Q: バニティと通常のウォレットは安全性が同じですか？

**A:** 暗号アルゴリズムは同じです。バニティアドレスは目立つため、秘密鍵をより厳重に管理してください。

### Q: 料金はかかりますか？

**A:** GTokenTool のローカル生成にサービス料はかかりません。「即座にバニティが出る」といった代行生成の詐欺に注意してください。

### Q: 任意の文字を指定できますか？

**A:** できません。Base58 に準拠する必要があり、`0`、`O`、`I`、`l` は使用できません。

### Q: 秘密鍵を紛失しても復元できますか？

**A:** できません。秘密鍵を保存する中央サービスはなく、紛失すると永久に失われます。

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
