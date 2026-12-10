---
description: Sui 鏈批次生成錢包：本地生成地址與私鑰，匯出 Excel 備份。
---

# Sui鏈批次建立錢包教程

手動批次生成多個 Sui 錢包非常耗時，尤其是備份助記詞的過程。GTokenTool 的批次建立錢包工具只需輸入數量，即可在瀏覽器本地生成錢包地址與私鑰，並匯出 Excel 表格，方便匯入批次轉賬或做市工具。

批次生成完全在瀏覽器本地完成，不經過伺服器，也不收取費用。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 一臺可信的電腦，建議在生成前先斷開網路。
2. 使用 Chrome、Edge 等主流瀏覽器訪問 [https://sui.gtokentool.com](https://sui.gtokentool.com/)。
3. 該工具不需要連線錢包，也不消耗 SUI。
4. 生成後請立刻匯出 Excel 並離線備份私鑰；重新整理頁面後未匯出的錢包無法恢復。

## 操作步驟

### 1. 開啟批次建立錢包頁面

開啟：[https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

<figure><img src="../.gitbook/assets/sui-batch-wallet.png" alt="批次建立錢包頁面"><figcaption><p>批次建立錢包頁面：輸入數量</p></figcaption></figure>

### 2. 輸入數量並生成錢包

填寫要生成的錢包數量，點選「生成錢包」。瀏覽器會在本地生成地址與私鑰，並顯示在下方表格中。

<figure><img src="../.gitbook/assets/sui-batch-wallet-generated.png" alt="生成錢包結果"><figcaption><p>生成錢包：地址與私鑰列表</p></figcaption></figure>

### 3. 匯出 Excel 並備份

點選「匯出Excel」，把地址與私鑰儲存到本地。建議離線備份，不要上傳到網盤或聊天工具。

## 結果與注意事項

* 批次生成錢包屬於公益功能，**不收取費用**。
* 私鑰僅用於生成與後續匯入，生成過程在瀏覽器本地完成，平臺不會儲存。
* 生成的錢包建議作為臨時錢包使用，不要存入核心資產。
* 重新整理或關閉頁面後，未匯出的錢包無法恢復，請務必先匯出備份。
* 匯入批次轉賬、市值機器人等工具後，建議先小額測試。

## 常見問題

### Q: 錢包是在本地生成的嗎？

**A:** 是。地址與私鑰由瀏覽器本地生成，不經過伺服器。仍建議斷網操作，並在可信裝置上使用。

### Q: 匯出的私鑰是什麼格式？

**A:** 表格包含錢包地址與 Base64 私鑰兩列，可直接匯入本平臺的批次工具。

### Q: 批次生成錢包安全嗎？

**A:** 生成過程本地完成，平臺不儲存私鑰；風險主要來自裝置環境與私鑰保管。請使用專用裝置、及時匯出並離線儲存，不要截圖或轉發私鑰。

## 連線 GTokenTool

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
