---
description: Solana / GTokenTool 使用中常見 Program Error 提示及對應處理思路。
---

# Solana鏈上常見報錯資訊整理

鏈上報錯通常來自某條指令失敗。錢包或頁面裡的 `Instruction #N Failed` 表示第 N 條指令出錯；下面整理幾類高頻含義。

## 準備事項

1. 複製完整報錯原文（含 Instruction 編號）。
2. 在 [Solscan](https://solscan.io) 開啟交易簽名檢視日誌。
3. 確認網路是 Mainnet、錢包餘額足夠。

## 常見報錯

### Account is frozen

**含義：** 代幣賬戶被凍結。未放棄凍結許可權時，擁有凍結許可權的一方可凍結 ATA，導致無法轉賬或交易。

**處理：** 若你是發行方，檢查是否誤凍結；交易對方賬戶被凍則無法成交。發幣後若需上 DEX，通常應放棄凍結許可權。

### Instruction #N Failed - InvalidInput / null

**含義：** 第 N 條指令引數不合法或輸入為空。

**處理：** 檢查代幣地址、數量、池型別、滑點、開盤時間等是否填錯；重新整理頁面後重試；不要用測試網地址在主網提交。

### insufficient funds

**含義：** 餘額不足（SOL 或某 SPL）。

**處理：** 補充 SOL（服務費 + 租金 + 優先費）或補充對應代幣數量後再提交。

### 其他排查順序

1. 換官方 RPC / 稍後再試（擁堵時易超時）。
2. 清除站點快取（見[清快取教程](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)）。
3. 確認選對池型別（撤錯 DEX 會提示無倉位）。
4. 到 Telegram 群提問時附上**交易簽名**與截圖。

## 常見問題

### Q: 報錯裡的 #3、#5 有固定含義嗎？

**A:** 編號只表示指令順序，具體原因要看該指令的程式日誌，不能單憑數字判斷。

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
