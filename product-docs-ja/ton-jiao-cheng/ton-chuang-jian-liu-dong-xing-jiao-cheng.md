---
description: STON.fi で TON トークンの流動性プールを作成し、初期価格を設定します。
---

# TON 流動性の作成

流動性作成ツールは、STON.fi 上で TON と特定の Jetton の取引ペアを作成します。トークンを選び、両側の数量を入力すると、最初の入金比率が初期価格を決めます。確認してウォレットで署名すればプールが作成され、LP を取得できます。トークン発行後の初回ローンチに向いています。

プラットフォームのサービス料は **2 TON/ウォレット操作** で、オンチェーン Gas は別途です。ウォレット接続に対応し、秘密鍵やニーモニックをインポートしてローカル署名することもできます。

## 準備

1. Tonkeeper ウォレット（[Tonkeeper ウォレットのインストール](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）、またはインポートする秘密鍵 / ニーモニック。
2. ウォレットに十分な TON と、ペアにする Jetton。両側の価値は計画する開始価格に合わせて用意します。
3. 対象 Jetton のメインコントラクトアドレス。
4. プラットフォームのサービス料は 2 TON/ウォレット操作、オンチェーン Gas は別途。複数ウォレットをインポートする場合はウォレット数で課金されます。

## 操作手順

### 1. 流動性作成ページを開く

開きます：[https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="流動性の作成"><figcaption><p>流動性作成ページ</p></figcaption></figure>

### 2. ウォレットを準備

* **接続済みウォレット**：右上で接続したウォレットをそのまま使い、秘密鍵の入力は不要です。
* **秘密鍵 / ニーモニック**：ウォレット欄でインポート。鍵はローカル署名にのみ使われ、アップロードされません。

インポート後、ウォレットアドレスと TON 残高が表示されます。

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="ウォレットを準備"><figcaption><p>ウォレットを接続するか、下で秘密鍵 / ニーモニックをインポート</p></figcaption></figure>

### 3. DEX を選択

「DEX 選択」で **STON.fi** を確認します。現在は STON.fi のみ対応し、他の DEX は接続準備中です。

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="DEX を選択"><figcaption><p>赤枠：STON.fi を選択</p></figcaption></figure>

### 4. Token A と Token B を設定

* **Token A**：デフォルトは TON ネイティブトークン。プールに入れる TON 数量を入力。
* **Token B**：Jetton のメインコントラクトアドレスを検索または貼り付け、プールに入れるトークン数量を入力。
* 両側の数量から**推定初期価格**と**推定取得 LP** が計算されます。

最初の入金比率がプールの初期価格です。たとえば 100 TON と 10,000 トークンを入れると、初期価格は 1 TON = 100 トークンです。

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Token A/B を設定"><figcaption><p>赤枠：Token B を選び、両側の数量を入力</p></figcaption></figure>

### 5. スリッページと費用を確認

* **スリッページ（%）**：デフォルト 1%。推定取得 LP をこの比率で下方調整した値が最低受取 LP になります。
* **サービス料**：ウォレット操作 1 回あたり 2 TON、オンチェーン Gas は別途。
* ウォレットの TON と Jetton 残高が十分か確認します。

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="スリッページと費用"><figcaption><p>赤枠：スリッページ。下にサービス料の説明</p></figcaption></figure>

### 6. 流動性を作成

「流動性を作成」をクリックし、ウォレットで取引を確認します。オンチェーン完了を待つと、プールが STON.fi に表示され、LP がウォレットへ入ります。

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="流動性を作成ボタン"><figcaption><p>赤枠：流動性を作成。ウォレット接続と情報入力後にボタンが有効になります</p></figcaption></figure>

## 結果と注意点

* ウォレット確認後、ページにプール情報と LP 数量が表示されれば作成成功です。STON.fi や TON のブロックエクスプローラーで確認できます。
* 初期価格は最初の入金比率で決まります。作成後は流動性の追加 / 削除や取引で比率を変えられますが、価格を直接変更することはできません。
* プラットフォームのサービス料は 2 TON/ウォレット操作、オンチェーン Gas は別途。複数ウォレットをインポートする場合はウォレット数で課金されます。
* 作成前にトークンコントラクトアドレスと数量を確認してください。作成後、プール内の資産はシェアに応じてロックされ、撤去には流動性削除の操作が必要です。

## よくある質問

### Q: 初期価格はどう決まりますか？

**A:** 最初の入金の両側数量の比率で決まります。100 TON と 10,000 トークンなら、初期価格は 1 TON = 100 トークンです。

### Q: プール作成にいくらかかりますか？

**A:** プラットフォームのサービス料は 2 TON/ウォレット操作、オンチェーン Gas は別途です。ウォレットの確認画面の金額が基準です。

### Q: STON.fi で直接作成するのとの違いは？

**A:** ここではトークン選択、数量入力、初期価格と LP の計算を 1 ページにまとめ、ウォレットのインポートによる一括操作にも対応しています。プラットフォームは 2 TON/ウォレット操作のサービス料を徴収します。STON.fi で直接操作する場合はこのサービス料はかかりませんが、手順が多くなります。

### Q: 作成後に初期価格を変更できますか？

**A:** 直接は変更できません。価格はプールの現在の両側資産比率で決まり、以降は流動性の追加 / 削除や取引で比率が変わります。

### Q: 他の DEX に対応していますか？

**A:** 現在は STON.fi のみで、他の DEX は接続準備中です。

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
