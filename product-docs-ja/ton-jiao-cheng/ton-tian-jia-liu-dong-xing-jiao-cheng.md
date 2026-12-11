---
description: 既存の STON.fi プールに流動性を追加し、プール比率に合わせて反対側を自動計算します。
---

# TON 流動性の追加

流動性追加ツールは、**すでに存在する** STON.fi プールへ流動性を加えます。取引ペアを選び、片側の数量を入力すると、ページが現在のプール比率に合わせて反対側を自動計算し、確認後に LP を取得します。プール作成後に追加したい場合に向いています。

プラットフォームのサービス料は **2 TON/ウォレット操作** で、オンチェーン Gas は別途です。ウォレット接続にも、秘密鍵 / ニーモニックのインポートによるローカル署名にも対応します。

## 準備

1. Tonkeeper ウォレット（[Tonkeeper ウォレットのインストール](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）、またはインポートする秘密鍵 / ニーモニック。
2. 対象プールがすでに存在し、追加する取引ペア（例 TON / USD₮）が分かっていること。
3. ウォレットに TON と該当 Jetton。プール比率に合わせて両側を用意します。
4. プラットフォームのサービス料は 2 TON/ウォレット操作、オンチェーン Gas は別途。

## 操作手順

### 1. 流動性追加ページを開く

開きます：[https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="流動性の追加"><figcaption><p>流動性追加ページ</p></figcaption></figure>

### 2. 取引ペアを選択

「取引ペアを選択」で対象トークンと基軸トークンを確認し、対応する STON.fi プールを選びます。

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="取引ペアを選択"><figcaption><p>赤枠：TON / USD₮ などの取引ペアを確認</p></figcaption></figure>

### 3. 投入数量を設定

「投入数量を設定」で片側の数量を入力します。

* **自動計算**：片側を入力すると、もう片側が現在のプール比率で自動的に合わされます。
* **手動入力**：両側を手動で入力。プール比率から大きく外れるとページが注意を表示します。

追加後は LP シェアに応じて LP トークンを取得します。

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="投入数量を設定"><figcaption><p>赤枠：TON または USD₮ の片側に数量を入力</p></figcaption></figure>

### 4. 取引プレビューを確認

右側の「取引プレビュー」に、今回投入する両側の数量、推定取得 LP、追加後の LP 比率、スリッページ、サービス料、ネットワーク Gas が表示されます。

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="取引プレビュー"><figcaption><p>取引プレビュー：投入数量、推定 LP、スリッページ、サービス料</p></figcaption></figure>

### 5. 流動性を追加

「流動性を追加」をクリックし、ウォレットで取引を確認します。オンチェーン完了を待つと LP がウォレットへ入り、プール両側の準備高が同期して増えます。

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="流動性を追加ボタン"><figcaption><p>赤枠：ウォレット接続後に「流動性を追加」</p></figcaption></figure>

## 結果と注意点

* ウォレット確認後、ページに取引成功と LP 数量が表示されれば追加完了です。STON.fi や TON のブロックエクスプローラーで確認できます。
* 両側の資産はプールの現在比率に合わせて調整されます。片側だけ入力した場合、反対側はページが自動計算します。
* プラットフォームのサービス料は 2 TON/ウォレット操作、オンチェーン Gas は別途。ページとウォレットの確認画面が基準です。
* 追加後の LP 価値はプール内の資産比率で変動し、インパーマネントロスの要素を含みます。手数料収益は LP 価値に反映されます。

## よくある質問

### Q: 両側の数量は同じ価値である必要がありますか？

**A:** ページがプールの現在比率に合わせて反対側を自動計算し、両側の価値がほぼ等しくなるようにします。手動で比率から大きく外れると注意が表示されます。

### Q: 流動性追加のサービス料は？

**A:** プラットフォームのサービス料は 2 TON/ウォレット操作、オンチェーン Gas は別途です。ウォレットの確認画面の金額が基準です。

### Q: 追加後にどう撤出しますか？

**A:** [TON 流動性の削除](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng) を使い、LP ポジションと撤出比率を選んで両側の資産を償還します。

### Q: 収益はどこから来ますか？

**A:** プールの取引手数料で、LP トークンの価値増加として現れます。ページは日次収益を別途表示しません。

### Q: 複数ウォレットで追加できますか？

**A:** できます。ウォレット操作と秘密鍵操作に対応し、複数ウォレットをインポートした場合はウォレットごとに署名し、サービス料も個別に計算します。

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
