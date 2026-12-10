---
description: 在本地批次生成 Solana 錢包地址與私鑰，可匯出 Excel，不收取服務費。
---

# Solana批次建立錢包地址

GTokenTool 的**批次生成錢包**工具在瀏覽器本地生成多個 Solana 地址與私鑰：填寫數量後點擊「生成錢包」，再可「匯出 Excel」。適合臨時地址矩陣、空投分發等場景。

平臺服務費為**無**。生成過程均在本地完成，平臺無法獲取助記詞或私鑰。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=7WbdDzfv_20" %}

## 準備事項

1. 一臺電腦或手機瀏覽器即可（本工具**無需連線錢包**）。
2. 生成後請立即匯出並妥善備份；建議僅作臨時錢包，不要存放核心資產。
3. 網路選擇 **Solana Mainnet**。演示截圖可能顯示「Connect」而未真正連線，本工具本身不要求連線。

## 操作步驟

### 1. 開啟批次生成錢包頁面

開啟頁面：[https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

右上角確認語言為中文、網路為 **Solana Mainnet**。頁面會提示：錢包生成過程均在本地電腦完成。

<figure><img src="../../.gitbook/assets/01-batch-create-wallet-form.png" alt="批次生成錢包表單"><figcaption><p>批次生成 SOL 錢包地址（輸入數量 / 生成錢包 / 匯出 Excel）</p></figcaption></figure>

### 2. 輸入數量並生成

在「輸入數量」中填寫要生成的錢包個數，點選「生成錢包」。頁面會列出地址與私鑰（base58）。

{% hint style="warning" %}
生成結果含私鑰。請勿截圖外傳，也不要在不可信裝置上操作。生成完成後請儘快匯出備份。
{% endhint %}

### 3. 匯出 Excel 並備份

點選「匯出 Excel」，將地址與私鑰儲存到本地。確認檔案可正常開啟後再關閉頁面。

{% hint style="info" %}
私鑰與生成均在前端本地完成，平臺不會儲存你的私鑰。生成的錢包建議僅作臨時使用，用完可丟棄；若要長期使用，必須自行妥善備份。
{% endhint %}

## 結果與注意事項

* 頁面列出地址與私鑰，且 Excel 可開啟核對，即表示生成完成。
* 服務費為無；鏈上後續操作仍需自備 SOL 支付網路費。
* 切勿把未備份的私鑰用於存放大額資產。

## 常見問題

### Q: 生成的錢包帶私鑰嗎？如何匯出？

**A:** 帶。每個錢包都會生成對應私鑰，可在生成後點擊「匯出 Excel」儲存。

### Q: 私鑰會上傳到平臺嗎？

**A:** 不會。生成與私鑰處理均在本地瀏覽器完成，平臺不會上傳或儲存私鑰。

### Q: 可以用來存核心資產嗎？

**A:** 不建議。請當作臨時錢包；若長期使用，務必離線備份私鑰/助記詞，並確認備份完整。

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
