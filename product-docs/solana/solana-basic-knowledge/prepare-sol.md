---
description: 為什麼操作 GTokenTool 必須準備 SOL，以及費用由哪些部分組成。
---

# 準備 SOL

## 什麼是 SOL？

SOL 是 Solana 的原生代幣，用於支付網路交易費，也可用於質押等。**1 SOL = 10⁹ lamports**（0.000000001 SOL = 1 lamport）。

## 為什麼要用 SOL？

在 GTokenTool 上發幣、建池、鎖倉、批次轉賬等，幾乎都會消耗：

* **網路費 / 優先費**（給驗證者）
* **賬戶租金**（建立 ATA、市場、鎖賬戶等，部分可在關戶後退回）
* **平臺服務費**（各工具頁面標價不同，如建池 0.08 SOL、建立鎖 0.02 SOL 等）

因此錢包裡必須預留足夠 SOL，不能「只有代幣沒有 SOL」。

## 操作建議

1. 從合規交易所提現 SOL 到你的 Phantom **Solana** 地址。
2. 按即將使用的工具把頁面標價的服務費 + 一點餘量加總後再轉。
3. 提交前再看一眼頁面費用行與錢包預估。

## 常見問題

### Q: 服務費失敗了還會扣嗎？

**A:** 多數工具在交易失敗時不收取平臺服務費，但仍可能損失少量網路費；以鏈上結果為準。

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
