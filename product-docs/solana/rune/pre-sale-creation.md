# ⏰ Solana預售建立

## 📌 核心摘要

* **功能定位**：Solana鏈上**代幣公平發射/預售配置工具**。用於設定代幣售賣規則，自動執行分發。
* **關鍵引數邏輯**：
  * **定價**：設定“單份價格(SOL)”和“單份數量(代幣)”。
  * **總量**：設定“總份數”，需確保錢包餘額 ≥ 總份數 × 單份數量。
  * **限購**：設定“單地址限購”份數，防止單一大戶壟斷。
  * **模式**：開關控制。**開**=現貨模式（付款即到賬）；**關**=預售模式（需手動/後續發放）。
* **前置條件**：需持有代幣地址，且錢包內有足額代幣用於分發，以及SOL支付Gas。

## 影片教程

{% embed url="https://youtu.be/yozU3RQlW3I" %}

## 建立預售具體步驟

### 1. 連線錢包

建立 SOL 預售連結：[https://sol.gtokentool.com/zh-CN/presale](https://sol.gtokentool.com/zh-CN/presale)

進入建立符文頁面，點選右上角“`Connect`”連線錢包，並選擇 Main 網路節點。這裡使用測試網來演示。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-04-35.png" alt=""><figcaption><p>連線錢包並選擇網路</p></figcaption></figure>

### 2. 填寫具體引數

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-10-27.png" alt=""><figcaption><p>填寫具體引數</p></figcaption></figure>

**名稱：**&#x8BBE;置您要建立的主題名稱。

**代幣地址：**&#x8F93;入您要建立預售的代幣的地址，不支援手續費代幣。

**單份價格（SOL）：**&#x8BBE;置每份的價格，支援倍投。

**單份數量：**&#x8BBE;置每份可得到多少代幣數量。

**總份數：**&#x8BBE;置總預售份數，確保賬戶中有足夠的代幣數量（總份數\*單份數量），否則會建立失敗，損失自己承擔。

**單地址限購：**&#x9650;制每個地址最多購買多少份。

**即時獲取代幣：**&#x6253;開按鈕是符文，關閉按鈕是預售。

### 3. 點選“確定”，建立預售

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-13-17.png" alt=""><figcaption><p>第一次錢包確認</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-14-53.png" alt=""><figcaption><p>第二次錢包確認</p></figcaption></figure>

建立成功後，將彈出提示“建立成功”。之後，您可以在“`管理符文`”中檢視預售情況。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-15-08.png" alt=""><figcaption><p>建立成功提示</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-16-41.png" alt=""><figcaption><p>符文列表</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-17-20.png" alt=""><figcaption><p>檢視符文</p></figcaption></figure>

## ❓常見問題 FAQ

### Q: 在哪裡檢視已建立的符文？

**A:** 在[管理符文](https://sol.gtokentool.com/zh-CN/presale/managementPresale)頁面可以檢視，注意連線對應的錢包。

### Q: 符文建立後可以修改名稱、供應量嗎？

**A:** 一旦上鍊不可修改。

### Q: 建立符文是怎麼收費的？

**A:** 建立需要0.5 SOL左右 Solana 執行交易的費用，每賣出一份抽取收益的2%。

### 🤝 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **🐦 Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **📚 官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **💻 開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> ⚠️ 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
