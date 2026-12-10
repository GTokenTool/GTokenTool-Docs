---
description: 用多個匯入錢包在同一筆 Jito Bundle 裡買入 pump.fun 代幣。
---

# Pump一鍵買入教程

「匯入錢包批次買入」支援多個錢包經路由在同一筆 Jito Bundle 裡一起買入。頁面介紹寫明：Pump 內盤和 PumpSwap 最多約 **10** 個錢包，Raydium 約 **15** 個；服務費 **0.005 SOL/錢包**（會員 0.001 SOL），連同 Jito 小費由**第一個匯入錢包**支付；滑點固定 100%。

## 影片教程

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation.md)），網路為 **Solana Mainnet**。
2. 要買入的代幣地址，以及用於買入的匯入錢包。
3. 每個錢包按頁面指南預留：行內買入金額 × 1.01，再加約 0.007 SOL 的 Gas；第一個匯入錢包還要覆蓋服務費合計與 Jito 小費。
4. **費用（以頁面當前顯示為準）**：費用顯示 **0.005 SOL**；賄賂小費檔位預設 **0.0001** / 高速 **0.0003** / 極速 **0.0008** SOL。

## 操作步驟

### 1. 開啟匯入錢包批次買入頁面

開啟：[https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

頁面標題為「匯入錢包批次買入」。點選 **Connect** 連線錢包。

<figure><img src="../../.gitbook/assets/pump-buy-01-full.png" alt="匯入錢包批次買入未連線整頁"><figcaption><p>未連線時的整頁：買入代幣、錢包列表與加速小費</p></figcaption></figure>

### 2. 填寫買入代幣

在「01 買入代幣」中，按「請選擇或輸入代幣地址」填寫或選擇代幣。

<figure><img src="../../.gitbook/assets/pump-buy-02-token.png" alt="買入代幣空輸入"><figcaption><p>選擇或輸入要買入的代幣地址</p></figcaption></figure>

### 3. （選填）買入到指定地址

「買入代幣到指定地址（選填）」的佔位說明：買入的 TOKEN 到指定地址，如不填寫則買入至對應賬戶。可使用「當前錢包」按鈕（按頁面提示）。

<figure><img src="../../.gitbook/assets/pump-buy-03-recv-optional.png" alt="買入到指定地址選填"><figcaption><p>可選填寫接收地址；不填則買入到對應匯入賬戶</p></figcaption></figure>

### 4. 匯入錢包並填寫購買數量

在「02 錢包列表」點選「匯入錢包」。空狀態提示：還沒有匯入錢包，點「匯入錢包」新增。表格列包括：#、地址、SOL 餘額、購買數量、操作。合計區顯示地址數量、SOL 餘額、買入總數量。

{% hint style="warning" %}
私鑰僅在本地用於簽名。請勿把私鑰發給他人。匯入後可用「重新整理錢包」核對餘額，再填寫每行購買數量。
{% endhint %}

<figure><img src="../../.gitbook/assets/pump-buy-04-wallets-empty.png" alt="批次買入錢包列表空狀態"><figcaption><p>匯入錢包後填寫各行購買數量；未匯入時列表為空</p></figcaption></figure>

### 5. 設定賄賂小費並提交

在「03 加速小費」選擇預設 / 高速 / 極速或自定義小費。未連線時按鈕為 **Connect**；連線並核對買入總數量後，按頁面按鈕提交，並在錢包中確認。Bundle 未上鍊時，按指南不產生服務費與小費（本教程不展示成功雜湊截圖）。

<figure><img src="../../.gitbook/assets/pump-buy-05-tip-fee.png" alt="加速小費與費用 0.005 SOL"><figcaption><p>選擇賄賂小費檔位；費用顯示為 0.005 SOL</p></figcaption></figure>

## 結果與注意事項

* 所有買單作為一筆 Jito Bundle 一起發出：全有或全無。
* 第一個匯入錢包需覆蓋服務費 × 錢包數、Jito 小費，以及填寫接收地址時可能產生的代幣賬戶租金。
* 各錢包買入金額可以不同；有空行時通常無法提交。
* 頁面會自動判斷代幣仍在聯合曲線還是已到 PumpSwap；正在遷移中的代幣可能無法買入。

## 常見問題

### Q: 每個錢包需要準備多少 SOL？

**A:** 頁面指南寫：至少 行內金額 × 1.01 再加 0.007 SOL 的 Gas。第一個匯入錢包還要支付服務費與 Jito 小費。

### Q: 所有錢包買入金額必須一樣嗎？

**A:** 不必。每個匯入地址都有獨立的購買數量欄位。

### Q: 最多支援多少個錢包？

**A:** 介紹與指南寫：Pump 內盤和 PumpSwap 10 個；Raydium 15 個。請以頁面當前說明為準。

### Q: bundle 失敗還會扣服務費和小費嗎？

**A:** 按頁面說明，服務費和小費都在打包交易裡，bundle 沒上鍊就不會扣；只有真正上鍊的交易會付各自的網路費。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
