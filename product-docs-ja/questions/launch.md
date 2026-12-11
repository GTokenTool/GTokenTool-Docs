---
description: ロゴ設定、流動性追加、ロック、時価総額運用、そしてローンチ後に起こるよくある質問。
---

# 上場と流通

ロゴ設定、流動性追加、ロック、時価総額運用、そしてローンチ後のよくある質問をまとめています。具体的な操作は各機能のチュートリアルを参照してください。

## 関連チュートリアル

- [流動性とプール作成](../evm/liquidity/README.md)
- [ロック](../evm/lock/README.md)
- [時価総額ボット](../evm/market/README.md)

トークンは発行しただけでは価値が生まれません。その後のトークン管理、取引への対応、トラブル対応がプロジェクトの成否を左右します。このセクションでは、まさにその部分を扱います。

### 1. 発行したトークンはどこにありますか？

* すべての発行分は「トークン作成時に接続したウォレットアドレス」に入ります。

### 2. ウォレットにトークンが表示されないのはなぜですか？

* ウォレットによっては自動で表示されません。カスタムトークンの追加から手動で追加してください。

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. 発行後にソースコードを公開・検証するには？

* コントラクトの検証要件はチェーンごとに異なります：
* EVM 系チェーン（BSC、ETH、Base など）は既定でソースを公開済みのため、操作は不要です。
* X Layer は手動でのソース公開が必要です（[公開手順](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng)）。
* Solana、Sui、Ton は現時点でソース公開は不要です。
* TRON は手動でのソース公開が必要です（[公開手順](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)）。

### 4. 発行後に取引するには？

* 流動性プールを作成すると取引できるようになります。追加方法はチェーンや DEX によって異なります。詳しくは次のチュートリアルを参照してください。
* [Solana の Raydium AMM で流動性を作成するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana の Raydium CPMM で流動性を作成するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana でステーブルコイン（CLMM）の流動性を追加するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana の PumpSwap で流動性を作成して購入するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana の Meteora DLMM で流動性を作成するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [BNB Chain（BSC）で流動性を作成し 100% 事前購入するチュートリアル](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Sui の Cetus ステーブルプールを作成するチュートリアル](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. プールを作らなくても送金できますか？

* できます。トークン間の送金はプールの有無に依存せず、いつでも行えます。

### 6. トークンが高リスクと判定されるのはなぜですか？

* 標準トークンにリスクはありません。リスク管理やカストディのプラットフォームの多くは、コントラクトの権限、プール規模、保有分布などのルールでリスクを判定しており、判定ロジックは各社で異なります。追加発行やブラックリストのような複雑な機能は、高リスクと見なされやすいです。同じトークンでも、OKX では問題なし、Binance では問題あり、といったことが起こります。リスクが気になる場合は、**標準トークン**を作成するのがおすすめです。

### 7. トークンのアイコンやロゴが表示されないのはなぜですか？

* 表示ルールはウォレット、チェーン、プラットフォームごとに異なります。
* **有料表示：**Ave や TP ウォレットなど、有料で表示されるプラットフォームがあります。
* **自動表示：**OKX ウォレットなどは、Solana のアイコンを既定で表示する場合があります。
* **手動アップロード：**BSC や ETH などは、アイコンを手動でアップロードし、公式サイトや SNS の情報を提出して審査を受ける必要があります。
* **データ連携：**PancakeSwap や Trust ウォレットなどは、CMC・CG のデータを取り込んで表示します。
* アイコンの設定はグループ管理者 [@xuxugege](https://t.me/xuxugege) までご連絡ください。

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. トークンに価格が表示されないのはなぜですか？

* 価格表示はプラットフォームが決めます。
* 表示に対応：資金プールを作成して取引が始まれば、Ave、Dextool、GMGN などで価格が表示されます。OKX ウォレットでも表示される場合があります。
* 表示に非対応：TP ウォレットなどは「取引量の多さ、保有者数、プール規模」などの条件を満たした場合にのみ表示され、統一された基準はありません。

### 9. 公式サイトやホワイトペーパーは必要ですか？

* 資金と体制が許すなら、作成をおすすめします。成熟したプロジェクトでは、公式サイト、ホワイトペーパー、Telegram グループ、X アカウント、Medium ブログ、Discord が揃っているのが一般的です。
* さらに進める場合：
* 監査会社に依頼してトークン監査レポートを取得する。
* CMC（CoinMarketCap）への掲載を申請する。
* CG（CoinGecko）への掲載を申請する。

### 10. 発行したトークンを実店舗、企業、アプリと組み合わせられますか？

* 組み合わせの複雑さ次第ですが、一般的には難しいです。専任の技術担当が必要で、トークン自体のコンプライアンスも満たす必要があります。

### 11. 発行したトークンをほかのチェーンでも使えますか？

* 技術的には可能ですが、ブリッジの構築が必要です。ブリッジでトークンをあるチェーンから複数のチェーンへ移転します。ブリッジがなければ実現できません。

### 12. 発行後にプール作成やアイコン設定の資金がない場合、先にプレセールできますか？

* できます。プレセールは、トークンで事前に資金を集め、その資金でトークンを宣伝する仕組みです。
* [Runes プレセール](https://www.gtokentool.com/createInscription)、[IDO 私募プレセール](https://www.gtokentool.com/idov2?chainId=56)。

### 13. 資金プールは誰が作成できますか？

* 理論上はトークンを持つアドレスなら誰でも作成できますが、通常はプロジェクト側が作成します。「取引の手動開始」を有効にすると、プロジェクト側以外は作成できません。

### 14. **資金プールを作成した後、ユーザーはどこで取引しますか？**\* 基本的に、プールを作成した場所で取引します。BSC なら PancakeSwap、ETH なら Uniswap、Solana なら Raydium などです。

### 15. **トークンは OKX Web3 ウォレットや TP ウォレットのスワップで直接取引できますか？**\* できるとは限りません。ウォレットはアグリゲーター型 DEX を使っており、独自の要件を満たすトークンのみ対応します（TP のスワップ、Phantom 内蔵の Swap には明確な要件があります）。取引できない場合は、各ウォレットのサポートに確認してください。

### 16. **資金プールの作成にはいくら必要ですか？最低ラインはありますか？**\* 初回の流動性追加に、ネットワーク全体で共通の「最低ライン」はありません。理論上はごく少額でも構いません。いくら入れるか（USDT、BNB、ETH など）は予算と目的次第で、強制される基準はありません。

### 17. **投入する資金の多い・少ないで、何が変わりますか？**\* 基本的に、投入資金が多いほど取引できるトークン量が増えます。

* 100 USDT を入れると、ユーザーは 1 回 100\~200 USDT 分を購入できます。
* 10 USDT なら、ユーザーは 1 回 10 USDT 分しか購入できません。

### 18. 資金は少なく、ユーザーが多く買えるようにする方法はありますか？

* 通常は、プールに同額の USDT がないとユーザーは購入できません。ただし、ステーブルプールならこれが可能です。
* Solana なら[CLMM ステーブルプールの作成](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)で実現できます。「単一トークンでの流動性追加」で発行したミームトークンを追加するだけで、USDT のような価値担保トークンなしでもユーザーが購入できます。これが「小さなプールで大きな金額」を可能にする方法です。

### 19. **資金プールの作成時にトークンを全量入れる必要はありますか？手元に残せますか？**\* 残せます。初回の流動性追加では、総量を超えない範囲で任意の数量をプールに追加できます。全量をプールに入れる必要はなく、残す量は自由に決められます。

### 20. **プール内のトークンは買い切られますか？買い切られたらどうなりますか？**\* プールのコントラクトロジック上、トークンが完全に買い切られることはありません。買われるほどプール内のトークンは減りますが、価格は少しずつ上がります。残量は 0 に限りなく近づき、価格は無限大に近づいていくため、数量が 0 になることはなく、ゆっくり減っていくだけです。また、価格が上がるほど購入できる数量も少なくなります。プール内のトークンを増やしたい場合は、流動性を追加してください。

* <mark style="color:blue;">重要：</mark>プールのアドレスへ直接トークンを送金しないでください。プール内の USDT が引き出されてしまいます。

### 21. **プールに入れた資金は引き出せますか？**\* 流動性を追加すると、プール内のシェアを表す LP トークンを受け取ります。この LP トークンを焼却していなければ、いつでもプールから資産を引き出せます。引き出せる量は、その時点のプール残高によって変わります。

### 22. **他の人が自分のトークンを買うと、代金はどこへ行きますか？自分のアドレスに直接入りますか？**\* 直接は入りません。買い手の資金はプールに入り、プールが買い手にトークンを渡します。売却時は逆で、トークンがプールに入り、プールが買い手に資金を渡します。つまり、取引はすべてプールを介して成り立ちます。買い手の資金を手元に得たい場合は、流動性を撤去します。

* ユーザーが買う：資金をプールへ入金し、プールがユーザーへトークンを渡す。
* ユーザーが売る：トークンをプールへ入金し、プールがユーザーへ資金を渡す。
* プロジェクト側の受け取り：流動性を撤去して初めて、購入代金を得られます。

### 23. **他の人が自分のトークンを買った後、その人を凍結して売却させないようにできますか？**\* 発行したトークンにブラックリスト機能があれば可能です。ただし危険性が高く、この機能を持つトークンは高リスクと判定される可能性があります。

### 24. **トークンの価格はどう決まりますか？**\* 初回の流動性追加の比率で決まります。100 U と 100 トークンを入れると、上場価格は 1 U になります。100 U と 10000 トークンなら 0.01 U です。以下同様です。

* 100 USDT + 100 トークンを追加 → 初期価格 = 1 USDT / トークン
* 100 USDT + 10000 トークンを追加 → 初期価格 = 0.01 USDT / トークン
* 価格の上下は売買だけで決まります。買いが売りを上回れば上がり、逆なら下がります。買われるほど上がり、売られるほど下がる、ということです。

### 25. **トークンの価格は固定できますか？**\* ステーブルプールを作成すると、価格変動を狭いレンジに抑えられ、相対的に安定させられます。

* [Solana で CLMM ステーブルプールを作成するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana の Meteora DLMM で流動性を作成するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Sui の Cetus ステーブルプールを作成するチュートリアル](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. **Solana でプールを作成するにはマーケット ID が必要、というのは本当ですか？**\* 半分だけ正しいです。Solana では 6 種類のプールタイプ（AMM、AMM V4、CPMM、CLMM、PumpSwap、DLMM ステーブルプール）を利用できます。このうちマーケット ID が必要なのは AMM のみです（AMM の作成前にマーケット ID を作成する必要があり、そのコストもかかります）。この費用をかけたくない場合は、ほかのタイプを選んで作成してください。詳しくは次のチュートリアルを参照してください。

* [Solana の Raydium AMM で流動性を作成するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana の Raydium CPMM で流動性を作成するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana でステーブルコイン（CLMM）の流動性を追加するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana の PumpSwap で流動性を作成して購入するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana の Meteora DLMM で流動性を作成するチュートリアル](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. **マーケット ID とは結局何ですか？**\* Openbook Market ID は、トークンを DeFi プラットフォームで取引するための固有の ID です。この ID によって各取引プラットフォームが流動性を認識するため、1 つの ID は 1 つの取引ペア（USDT/SOL など）にしか対応しません。過去の仕組みで、必須の操作ではありません。

* [マーケット ID の作成ツール](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket)、[マーケット ID の作成チュートリアル](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation)。

### 28. **資金プールを作成済みなのに、取引時に流動性不足と表示されるのはなぜですか？**\* 流動性不足の原因は通常 2 つです。

* DEX がその流動性に対応していない（例：OKX ウォレットのアグリゲーター DEX は一部のプールに非対応）。
* 取引数量がプール内のトークン量を超えている。流動性を追加するか、取引金額を下げてください。

### 29. 作成した流動性が BNB ペアの場合、USDT で購入できますか？

* 問題ありません。プールが USDT を自動で BNB に交換してプール内に保持するため、そのままスワップできます。
