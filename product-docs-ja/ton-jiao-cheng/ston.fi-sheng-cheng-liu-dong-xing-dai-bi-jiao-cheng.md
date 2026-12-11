---
description: STON.fi で TON トークンに流動性を追加し、LP Token を生成する完全な手順。
---

# STON.fi で流動性トークンを生成

STON.fi は TON の主要な AMM 分散型取引所の 1 つで、TON と任意の Jetton でプールを作成し、流動性の追加・削除ができます。流動性を追加すると、プール内のシェアを表す LP Token を取得します。取引で発生する手数料は LP Token の価値に反映されます。

このチュートリアルでは「ウォレット接続 → トークン選択 → 数量入力 → 確認」の順に、STON.fi で流動性を追加し LP Token を生成する完全な流れを説明します。

## 準備

1. TON ウォレット：Tonkeeper（[インストール手順](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）、OpenMask、MyTonWallet。
2. Gas を支払うメインネット TON。少なくとも 5〜10 TON を用意することを推奨。
3. 流動性を提供するトークンペア。両側の価値はほぼ等しくします。
4. トークンコントラクトアドレスと数量を確認。プール作成と Gas で通常約 1.7 TON の追加支出が必要で、ウォレットに少なくとも 2.7 TON がないと取引を開始できません。
5. 安全上の注意：公式チャネルからウォレットをダウンロードし、まず少額で試してから大口を操作します。ニーモニックはオフライン保存。

## 操作手順

### 1. ウォレットを接続

STON.fi 公式サイトを開きます：[https://app.ston.fi/pools](https://app.ston.fi/pools)。右上の`Connect Wallet`をクリックしてウォレットを接続します。

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

ウォレット一覧が表示されるので、Tonkeeper を選び、ウォレット拡張のダイアログで接続をクリックします。

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. 流動性を生成

ページの`Add liquidity`をクリックし、プールに追加するトークンを選びます。

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

トークンコントラクトアドレスを入力し、追加するトークン数量を決定します。

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. 取引を確認

問題がなければ`Confirm`をクリックし、表示されるウォレットで確認します。

## 結果と注意事項

* ウォレット確認後、プールページに対応する LP Token が表示されれば流動性の追加成功です。
* プール作成と Gas で通常約 1.7 TON の追加支出が必要で、ウォレットに少なくとも 2.7 TON がないと取引を開始できません。
* LP Token の価値はプール内の資産比率で変動します。これは AMM プールの正常な現象で、インパーマネントロスの要素を含みます。手数料収益は LP Token の価値増加に反映され、STON.fi が別途表示することはありません。
* STON.fi で直接操作したくない場合、GTokenTool の TON サイトにも流動性ツールがあります。プラットフォームのサービス料は 2 TON/回、オンチェーン Gas は別途：[流動性の作成](https://ton.gtokentool.com/fluidity/create) · [流動性の追加](https://ton.gtokentool.com/fluidity/add) · [流動性の削除](https://ton.gtokentool.com/fluidity/remove) · [流動性のバーン](https://ton.gtokentool.com/fluidity/burn)

## よくある質問

### Q: STON でトークンのアイコンが表示されません。

**A:** STON で申請を完了し、プールに 1 万 U 以上の流動性があると、STON のデフォルト一覧に入りアイコンが表示されます。申請リンク：[https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### Q: 流動性作成時に残高不足と表示されます。

**A:** STON でプールを作成するには Gas を含めて約 1.7 TON の追加支出が必要で、ウォレットに少なくとも 2.7 TON がないと取引を開始できません。

### Q: STON での取引に手数料はかかりますか？

**A:** 取引ごとに 0.3% の手数料がかかり、うち 0.2% はプール規模の拡大と流動性提供者への支払い、0.1% は STON.fi プロトコルへの支払いです。

### Q: LP Token の価値が変動するのはなぜ？

**A:** AMM プールの正常な現象で、価値はプール内の資産比率に応じて変化し、インパーマネントロスの要素を含みます。

### Q: 流動性追加後に収益が見えないのはなぜ？

**A:** 収益は LP Token 自体の価値増加として現れ、STON.fi は手数料収益を別途表示しません。

### Q: 最小の流動性追加量は？

**A:** 理論上は最低限がありませんが、Gas の比率が高すぎると不経済です。少なくとも 10 TON 以上の価値を推奨します。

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
