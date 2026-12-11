---
description: Sui トークンのバーン：トークン管理ページで保有トークンを焼却します。
---

# Sui トークンのバーン

GTokenTool の Sui トークン管理ページにはバーン機能が組み込まれています。「トークン管理」を開き、トークンを検索または選択して「トークンをバーン」タブに切り替えるだけで、ウォレット内のトークン分を焼却できます。別ページへ移動する必要はありません。バーンは総供給量を永久に減らし、すべてオンチェーンで行われます。

プラットフォームのサービス料は **1 SUI / 件** で、ネットワーク Gas は別途です。

## 動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備

1. Sui Wallet（現名称 Slush）をインストール：[Sui Wallet のインストールと使い方](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. ウォレットに少なくとも **2 SUI**：サービス料 1 SUI とネットワーク Gas。
3. バーンするトークンが現在接続中のウォレットにあること。

## 操作手順

### 1. トークン管理を開いてウォレットを接続

トークン管理：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上でネットワークが「メインネット」であることを確認し、「ウォレットを接続」をクリック。Sui Wallet（Slush）を推奨します。

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="右上でウォレットを接続"><figcaption><p>右上でメインネットを確認し「ウォレットを接続」</p></figcaption></figure>

### 2. トークンを検索または選択

「トークンを検索」にトークンアドレスを入力して「検索」をクリックするか、「マイトークン」でバーンするトークンを直接クリックします。

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="トークンを検索または選択"><figcaption><p>トークンを検索、または「マイトークン」から選択</p></figcaption></figure>

### 3. 「トークンをバーン」に切り替えて数量を入力

上部の「トークンをバーン」タブをクリックし、「金額」に焼却するトークン数量を入力します。

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="トークン管理の操作"><figcaption><p>トークン管理：該当タブの操作エリア</p></figcaption></figure>

### 4. 「バーン」をクリックしてウォレットで確認

数量を確認して「バーン」をクリックし、ウォレットのダイアログで取引を確認します。ページに費用 1 SUI が表示されます。

### 5. 結果を確認

成功すると取引ハッシュが表示されます。ハッシュをクリックすると Suiscan でバーン結果を確認できます。

## 結果と注意点

* 取引ハッシュが表示され、Suiscan で確認できればバーン成功です。
* バーンは**総供給量を永久に減らし、取り消せません**。トークンと数量を確認してから署名してください。
* 該当トークンの権限（TreasuryCap）を保持している必要があり、現在のウォレットが保有する分だけ焼却できます。
* サービス料は **1 SUI / 件**、ネットワーク Gas は別途です。

## よくある質問

### Q: バーンの入口はどこですか？

**A:** 「トークン管理」を開き、トークンを選択して上部の「トークンをバーン」タブをクリックします。

### Q: バーンは取り消せますか？

**A:** できません。総供給量が永久に減り、取引確認後は復元できません。数量をよく確認してください。

### Q: 権限がないと表示されるのはなぜ？

**A:** バーンにはそのトークンの TreasuryCap（追加発行 / バーン権限）が必要です。権限を他のアドレスへ移転済み、または放棄済みの場合は操作できません。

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
