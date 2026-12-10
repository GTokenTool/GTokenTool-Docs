---
description: 理解 Solana 常見鏈上地址型別，並用瀏覽器/工具核對 mint、ATA、池子與交易簽名。
hidden: true
---

# solana獲取鏈上地址工具對映使用教程

在 Solana 上操作發幣、加池、鎖倉時，會遇到多種「地址」：錢包地址、代幣 mint、關聯代幣賬戶（ATA）、流動性池、Market ID、交易簽名等。弄清對映關係，能減少轉錯賬戶、找錯池子的問題。

## 影片教程

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## 準備事項

1. 瀏覽器開啟 [Solscan](https://solscan.io) 或 [Solana Explorer](https://explorer.solana.com)。
2. 準備好要核對的字串（從 GTokenTool 成功彈窗或錢包活動複製）。
3. 網路選擇 **Mainnet**。

## 操作步驟

### 1. 分清常見地址型別

| 型別                 | 是什麼              | 典型用途                                 |
| ------------------ | ---------------- | ------------------------------------ |
| 錢包地址               | 使用者賬戶             | 收款、連線 DApp                           |
| Mint               | 代幣「合約」標識         | 發幣結果、加池選幣                            |
| ATA                | 某錢包下某 mint 的代幣賬戶 | 持倉、租金回收                              |
| 池子 / AMM ID        | 流動性池賬戶           | 交易、撤池、燃燒                             |
| OpenBook Market ID | 訂單簿市場（若仍出現）      | 舊版官方 AMM；GTokenTool AMM V4 建池時通常自動建立 |
| 交易簽名 (signature)   | 一筆交易的 ID         | 在瀏覽器查詳情                              |

### 2. 在區塊瀏覽器中貼上查詢

把地址或簽名貼到 Solscan 搜尋框：

* Mint 頁可看供應量、許可權、持有人。
* 交易頁可看指令列表、內部賬戶（常能找到新建立的市場或池賬戶）。
* 賬戶頁可看 token 餘額與 owner。

### 3. 與 GTokenTool 頁面對照

* 發幣成功 → 儲存 **mint**。
* CreatePool 成功 → 儲存 **池子地址 / LP**（若交易詳情裡出現 Market 賬戶也可一併儲存）。
* 鎖倉 → 在管理鎖與交易詳情中核對鎖賬戶。
* 租金回收、遷移等工具操作的是 **ATA / 代幣賬戶**，不是 mint 本身。

### 4. 本地錢包助手（可選）

若使用 [本地錢包助手](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant)，僅在可信裝置儲存加密私鑰，便於多工具呼叫；仍須自行備份。

## 結果與注意事項

* Solana 地址為 Base58，長度多為 32–44 字元量級；**改動一位仍可能「像」有效地址但無法找回**，轉賬前務必完整核對。詳見[地址使用注意事項](../solana-basic-knowledge/precautions-for-using-solana-addresses.md)。
* 不要向「池子地址」隨意轉代幣充值；加池必須走官方/工具的加池指令。

## 常見問題

### Q: 為什麼影片裡的入口和現在不一樣？

**A:** 產品改版後部分工具已合併（例如建池統一到 CreatePool）。以現網 URL 與本頁表格為準，影片作概念參考。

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
