---
description: Solana 賬戶租金是什麼，為何可退，以及和 ATA、工具服務費的關係。
---

# Solana 租金

Solana 用賬戶儲存資料。佔用儲存需要抵押 **租金（rent）**，以 SOL 計價；租金多少與賬戶資料大小有關。

## 要點

* 首次收到某個新 mint 時，常會自動建立 **ATA（關聯代幣賬戶）**，並鎖住約 **0.00204 SOL** 量級租金（具體以網路與賬戶型別為準）。
* 多數情況下，**關閉賬戶後租金退回**給賬戶所有者。
* GTokenTool 的[租金回收](../wallet-management/rent-withdrawal.md)等工具，就是掃描並關閉不再需要的代幣賬戶以取回租金（另計平臺服務費）。

## 和平臺服務費的區別

* **租金**：鏈上儲存抵押，可退（關戶後）。
* **平臺服務費**：工具服務定價，按各頁顯示收取。
* **網路費**：每筆交易給網路的費用。

## 常見問題

### Q: 建池、建市場為什麼一下子要很多 SOL？

**A:** 除平臺費外，還要建立多個程式賬戶並支付租金（例如 OpenBook 佇列、池賬戶）。這不是「礦工隨意加價」，而是賬戶建立成本。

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
