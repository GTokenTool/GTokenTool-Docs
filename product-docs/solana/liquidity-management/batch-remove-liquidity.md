---
description: 批次移除錢包內 PumpSwap LP 倉位；每個所選倉位服務費 0.001 SOL。
---

# Solana批次移除流動性教程

GTokenTool 的**批次移除流動性**工具會掃描當前錢包中的 **PumpSwap** LP 倉位並支援多選一鍵撤出。已鎖倉部分不會被批次移除，需到期後到管理鎖處理。

平臺服務費為 **每個所選倉位 0.001 SOL**（頁面摘要：`服務費 0.001 SOL × N`）。網路費另付。

## 準備事項

1. 持有 PumpSwap LP 的錢包（[Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），**Solana Mainnet**。
2. 按倉位數量預留 `0.001 SOL × 數量` + 網路費。
3. 若只需撤單一非 PumpSwap 池，請用[移除流動性](remove-liquidity.md)。

## 操作步驟

### 1. 開啟批次移除頁面並連線錢包

開啟頁面：[https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="批次移除流動性空態"><figcaption><p>批次移除流動性（倉位 0 / 服務費 0.001 SOL × 0）</p></figcaption></figure>

### 2. 檢視倉位概覽與清單

連線後頁面列出 LP 餘額大於 0 的 PumpSwap 倉位，並區分可移除 / 部分鎖倉 / 全部鎖倉。鎖倉中的 LP 不會進入批次移除。

### 3. 勾選要移除的倉位

每個倉位可獨立勾選。批次頁會撤出所選倉位的**全部** LP，不能只撤一部分；要部分撤請用單池移除頁。

### 4. 確認摘要並簽名

核對「已選中」「服務費 0.001 SOL × N」後點擊操作並在錢包確認。每個池子通常是獨立交易，錢包可能要求連續簽名。

## 結果與注意事項

* 撤出的 SOL 與代幣回到當前錢包。
* 鎖倉 LP 需到期後在[管理鎖](https://sol.gtokentool.com/zh-CN/locks/managementLock)領取/處理。

## 常見問題

### Q: 可以只選部分倉位嗎？

**A:** 可以，按勾選框多選。

### Q: 為什麼有多筆交易？

**A:** 每個池子單獨上鍊；頁面會逐筆傳送。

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
