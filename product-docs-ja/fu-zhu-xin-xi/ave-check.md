---
---

# Ave 検出をオールグリーンにするには？

Ave 検出のオールグリーンとは、Ave のセキュリティ検出ページでリスクがなく、すべての項目が緑で表示される状態です。下図のとおりです。

<figure><img src="../.gitbook/assets/Snipaste_2026-01-24_14-22-17.png" alt=""><figcaption><p>Ave オールグリーンの表示例</p></figcaption></figure>

## Ave 検出をオールグリーンにするには？

### 1. 標準コントラクトは自動でオールグリーン <a href="#id-1-biao-zhun-he-yue-zi-dong-quan-l" id="id-1-biao-zhun-he-yue-zi-dong-quan-l"></a>

GTokenTool で標準コントラクトを作成すると、Ave 検出は自動でオールグリーンになります。作成はこちら：[https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)

### 2. 配当コントラクトをオールグリーンにするには？ <a href="#id-2-fen-hong-he-yue-ru-he-quanl" id="id-2-fen-hong-he-yue-ru-he-quanl"></a>

配当コントラクトは Ave 検出でホワイトリストやブラックリストの指摘が出ることがありますが、心配は不要です。まずコントラクトの税率を変更する必要がないことを確認したうえで、**コントラクト権限を放棄**し、Ave の Telegram グループでボランティアのサポートに再確認を依頼すればオールグリーンになります。

* Ave Telegram グループ：[https://t.me/ave\_community\_zh](https://t.me/ave_community_zh)
* 依頼文の例：亲爱的管理,你好, 这是合约地址 (あなたのコントラクト) 已弃权 麻烦复查下 谢谢

管理者が対応しない場合は、有料の監査が必要という意味です。Ave は検出結果に「監査完了」のマークを付け、監査済みはデフォルトでオールグリーンになります。費用は 100U 程度です。

<figure><img src="../.gitbook/assets/Snipaste_2026-01-26_16-32-26.png" alt=""><figcaption></figcaption></figure>

### 3. 購入税率が 100% と表示される場合

コントラクト作成時に「手動開始」を有効にした場合、開始前は購入税率が 100% になります。他の人が買えないためです。手動開始後に、ホワイトリスト外のアドレス**（権限アドレスでもマーケティングアドレスでもない）**で数回購入し、誰でも買えることを示します。Ave がこれらの取引を検出すると、購入税率を自動で下げます。

### 4. 売却税率が正確でないのはなぜ？ <a href="#id-4-mai-chu-shuilwei-shen-me-bu-zhun-que" id="id-4-mai-chu-shuilwei-shen-me-bu-zhun-que"></a>

一部の配当コントラクトでは、Ave の売却税率が実際の設定より高く表示されます。原因は、ユーザーが売却するときに配当が行われ、税率が高く見えるためです。Ave は実際の売却状況に基づくため、表示税率が変動しやすくなります。解決方法は 2 つです。

1. ホワイトリスト外のアドレスで数回売却すると、Ave が売却税率を自動で下げます。
2. Ave の Telegram グループでサポートボランティアに申し立てると、再確認後に固定税率が表示され、変動しなくなります。
3. Ave でアイコンを申請する際に税率を入力すると、その後は固定されます。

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
