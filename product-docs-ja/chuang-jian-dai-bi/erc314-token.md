---
description: 世界で話題の新しい仕組み。スワップ不要で交換でき、取引クールダウンでサンドイッチ攻撃を防ぎます
---

# ERC314 トークン

## 動画チュートリアル

{% embed url="https://youtu.be/EJruZv9vP_w" %}

## 1. 概要

314 プロトコルは新しい実験的なトークン規格です。取引時の高い手数料と煩雑な承認フローを減らすことを目的としています。従来のスワップと違い、314 プロトコルでは「送金するだけで取引」が成立します。

* 買い：BNB をコントラクトアドレスへ送ると、トークンを受け取れます
* 売り：トークンをコントラクトアドレスへ送ると、BNB を受け取れます
* 取引クールダウン：同じアドレスでの取引は 30 秒に 1 回までです
* プールロック：設定したブロック範囲では、プロジェクト側もプールを引き出せません

## 2. 操作手順

ヒント：先に MetaMask をインストールしてください。手順はこちら：[https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### (1) ウォレットを接続

作成ページ [https://token.gtokentool.com/#/](https://token.gtokentool.com/#/) を開き、右上をクリックして MetaMask を接続し、メインネットに切り替えます（ここでは BSC テストネットを例にします）。

注：チェーンは既定でウォレットの接続先チェーンになります。

完了すると「ウォレットアドレス」が表示されます（下図）。

<figure><img src="https://lh7-us.googleusercontent.com/2gNL5Tmk66SC-5n-yP0q19PqA9mMByVVBFVPL06RtlpuPGp4dEzc1c7pNFsAV9SFE-9jfi-XGST3CXL4XZ524Jd2rHHPLsjaObZ-2doNmmVO4DZvMmjZDrlrcwKdYdLDnH4a9hUHSpjFIUreeHG3dF4" alt=""><figcaption><p>ウォレットを接続</p></figcaption></figure>

### (2) トークンモードを選択

ドロップダウンをクリックし、「ERC314」を選択します。

<figure><img src="https://lh7-us.googleusercontent.com/qvc8KnVqywG9WzZDdcABeWpjHI5qO6CEHBQbDGj4r3lxOMc7HRcIUpQeqBqp-OecfoB6W6m2fbnxEX1OuJfHmIPE1PKqx_9oI9DZGUrUTJfRWHC-2dmQi6oOytQRWcorwnctEYmX3mEAlXYV5Pd4PlI" alt=""><figcaption><p>ERC314 を選択</p></figcaption></figure>

### (3) トークン情報を入力

トークン情報を順に入力します。ここでは「G TOKEN」というトークンを作る想定で、次のように入力します。

* **トークン名：**&#x47; TOKEN
* **シンボル：**&#x47; T
* **精度：**&#x31;8（小数点以下の桁数）
* **発行総量：**&#x31;0000（トークン数量）
* **マーケティング手数料（%）：**&#x32;（整数で入力）
* **バーン手数料（%）：**&#x32;（整数で入力）
* **マーケティングウォレットアドレス：**&#x30;x89ed16F6BCb78d05d38E4765C10CF89e2a782D77
* **流動性用トークン残高：**&#x32;000（プールに追加するトークン数。総量を超えないようにしてください）
* **ロック期間（時間）：**&#x33;7025
* **保有者配当手数料（%）：**&#x33;（整数で入力）
* **配当の最低保有量：**&#x31;000
* **1 時間あたりのプールバーン（‰）：**&#x35;

<figure><img src="https://lh7-us.googleusercontent.com/8b8YwuccKdRGR7aP1j0k-ae-xjdyBDw7Ylspd1UZQxkG86WRUVu49i5MNrK_ELZVMN3nT9rgsuXcSGAar794UxHt2rLLULRwZ9ovb1BLUmQFREvBTo2qtaAOWrej4rQOCxFalzf9LgOJfAACh_KEaHk" alt="" width="563"><figcaption><p>トークン情報を入力</p></figcaption></figure>

入力が終わったら「`トークンを作成`」をクリックし、ガス代を支払えば完了です。

## よくある質問

### Q: 送金はできるのに取引できないのはなぜですか？

**A:** 発行直後のトークンは送金のみ可能で、まだ取引できません。取引できるようにするには、PancakeSwap で流動性プールを作成する必要があります。チュートリアル：[https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity](https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity)

### Q: マーケティングウォレットと配当はどのトークンで支払われますか？

**A:** マーケティングウォレットと保有者配当は、そのチェーンのガス代トークンで支払われます（BNB Chain なら BNB）。

### Q: 権限を放棄するとマーケティングウォレットの機能は使えなくなりますか？

**A:** マーケティングウォレットと権限ウォレットが同一の場合でも、権限を放棄した後でマーケティングウォレットの機能は問題なく使えます。流動性の追加・引き出し、流動性の管理も同様に可能です。

### Q: 初期トークン価格はどう計算しますか？

**A:** 初期価格 =「流動性用トークン残高」：「最初に送る BNB の数量」

### Q: 314 プロトコルは USDT や WBNB で取引・ペア設定できますか？

**A:** できません。314 プロトコルの取引は BNB のみです。

### Q: Ave でローソク足が表示されないのはなぜですか？

**A:** Ave には遅延があるため、流動性を追加した後に数回取引しないとローソク足は表示されません。

### GTokenTool へのリンク <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram**：[公式グループに参加](https://t.me/gtokentool)
* **X（Twitter）**：[最新情報をフォロー](https://x.com/gtokentool)
* **公式ドキュメント**：[GitBook ドキュメント](https://docs.gtokentool.com/)
* **ソースコード**：[GitHub リポジトリ](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **動画チュートリアル**：[YouTube チャンネル](https://www.youtube.com/@GTokenTool)

> リスクと免責事項
>
> GTokenTool は、理由の如何を問わず、本告知を随時変更・取消する権利を留保します。事前の通知は行いません。
>
> 本情報は参考目的であり、GTokenTool は本プラットフォーム上のいかなる仮想資産、製品、キャンペーンについても推奨・保証を行いません。仮想資産は価格変動が大きく、取引には大きなリスクが伴います。**慎重に判断してください。**
