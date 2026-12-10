---
description: 用一個錢包賣出，並用多個錢包在同一 Jito Bundle 中買入。
---

# Pump賣出並捆綁買入教程

「賣出並重新買入」用一個錢包賣出代幣，並用多個其他錢包在同一 Jito Bundle 中買入；賣出與買入在同一區塊完成。每個買入錢包使用自己的資金和數量。頁面費用顯示 **0.005 SOL**；表單費用說明寫：服務費按勾選的買入錢包每個 **0.005 SOL**（會員 0.001 SOL），由**賣出錢包**一次性支付；賄賂小費每輪只收一次，也由賣出錢包支付。空表單上沒有 DEX 下拉。

## 準備事項

1. 電腦或手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. 代幣合約地址；一個持有該代幣的賣出錢包；一個或多個有 SOL 的買入錢包。
3. 賣出錢包需留夠：服務費總額、本輪賄賂小費，以及網路費。
4. **費用**：底部「費用 0.005 SOL」。表單原文：服務費按勾選的買入錢包收費，每個 0.005 SOL（會員 0.001 SOL），總額由賣出錢包一次性支付；賄賂小費每輪只收一次，由賣出錢包支付，與勾選多少個買入錢包無關；網路費每筆單獨扣。指南另寫：服務費 0.005 SOL × 買入地址數（VIP 0.001），由賣出錢包一次付清。賄賂小費檔位 **0.0001 / 0.0003 / 0.0008** SOL。

## 操作步驟

### 1. 開啟賣出並重新買入頁面

開啟：[https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

頁面標題為「賣出並重新買入」。未連線時主操作為 **Connect**。空表單上沒有 DEX 選擇器。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="賣出並重新買入未連線整頁"><figcaption><p>未連線整頁：代幣地址、賣出錢包、買入錢包與加速小費；主操作為 Connect</p></figcaption></figure>

### 2. 輸入代幣地址

在「01 代幣地址」按「請選擇或輸入代幣地址」填寫。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="代幣地址空輸入"><figcaption><p>填寫要賣出並重新買入的代幣地址</p></figcaption></figure>

### 3. 可選：買入到指定地址

若需要，開啟或填寫「買入代幣到指定地址（選填）」。不填則按頁面預設邏輯買入到各買入錢包。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="買入到指定地址選填"><figcaption><p>可選的「買入代幣到指定地址（選填）」</p></figcaption></figure>

### 4. 配置賣出錢包

在「賣出錢包設定」填寫賣出錢包「私鑰」，並填寫「賣出數量 / TOKEN」（可用 MAX）。空狀態時錢包地址與餘額為空。

{% hint style="warning" %}
請只在官方頁面填寫私鑰。賣出錢包還要支付本輪服務費與賄賂小費，請預留足夠 SOL。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="賣出錢包空表"><figcaption><p>賣出錢包私鑰與賣出數量；未填寫時餘額為空</p></figcaption></figure>

### 5. 匯入買入錢包

在「02 買入錢包設定」點選「匯入錢包」。還可使用「重新整理錢包」「全部刪除」「轉賬」「歸集」。空狀態提示：還沒有匯入錢包，點「匯入錢包」新增。表格含勾選、地址、SOL 餘額、購買數量等列。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="買入錢包空列表"><figcaption><p>買入錢包列表為空時，點選「匯入錢包」新增並填寫購買數量</p></figcaption></figure>

### 6. 核對費用與加速小費

表單費用說明（原文）：

* 服務費：按勾選的買入錢包收費，每個 0.005 SOL（會員 0.001 SOL），總額由賣出錢包一次性支付。
* 賄賂小費：每輪只收一次，由賣出錢包支付，與勾選多少個買入錢包無關。
* 網路費：每筆交易單獨扣，誰發這筆交易就扣誰。

在「03 加速小費」選擇檔位或自定義。未連線時主操作為 **Connect**；底部費用 **0.005 SOL**。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="費用說明與加速小費"><figcaption><p>核對服務費、賄賂小費說明，選擇加速小費；未連線時為 Connect，費用 0.005 SOL</p></figcaption></figure>

## 結果與注意事項

* 賣出與買入在同一 Jito Bundle 中提交，整包成敗一致。
* 服務費按**勾選的買入錢包**計，由賣出錢包支付；請保證賣出錢包 SOL 充足。
* 空表單無 DEX 下拉。
* 本教程不展示已簽名或已提交結果。

## 常見問題

### Q: 服務費按誰計、由誰付？

**A:** 按勾選的買入錢包每個 0.005 SOL（會員 0.001），由賣出錢包一次性支付；賄賂小費每輪一次，也由賣出錢包支付。指南寫「0.005 SOL × 買入地址數（VIP 0.001），由賣出錢包一次付清」。

### Q: 空表單有沒有 DEX 下拉？

**A:** 沒有。

### Q: 「買入代幣到指定地址」必填嗎？

**A:** 否，標註為選填。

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
