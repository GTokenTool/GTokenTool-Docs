---
description: 在 Raydium 舊版（V2 / AMM）官方介面建立與移除流動性的輔助說明；推薦優先用 GTokenTool CreatePool。
---

# Raydium V2建立流動性 移除流動性教程

本篇說明在 **Raydium 官方舊版流動性介面**（常稱 V2 / 標準 AMM，依賴 OpenBook 市場）上加池與撤池的大致流程。若你主要使用 GTokenTool，更推薦直接走平臺建池頁，費用與步驟以現網為準。

## 準備事項

1. Phantom 等 Solana 錢包，網路主網。
2. 目標代幣一般需已**放棄凍結許可權**（否則官方創池可能報 `freeze authority enabled`）。可在 [代幣管理](https://sol.gtokentool.com/zh-CN/Token/management) 操作。
3. 若走官方舊版 V2 路徑，通常需要先有 **OpenBook Market ID**。在 GTokenTool 上請優先用 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) 選 **AMM V4**（流程會自動建立市場，不必再單獨維護「建立/查詢市場 ID」文件頁）。
4. 預留官方創池費、市場租金與網路費（數額隨 Raydium/OpenBook 配置變化，以各頁面顯示為準）。

## 操作步驟

### 方案推薦：GTokenTool 一站式建池

開啟 [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)，選擇 **AMM V4**（或 CPMM 等），按[流動性管理](../liquidity-management/)下對應教程操作。平臺服務費為 **0.08 SOL / 池**。

### 官方 V2 介面加池（輔助）

1. 準備好 Market ID 後開啟 Raydium 流動性相關頁面（官方域名與入口可能調整，請以 [raydium.io](https://raydium.io) 當前導航為準；舊文件常見 `v2.raydium.io/pools`）。若未及時儲存 Market ID，也可在 Solana 瀏覽器搜尋建立雜湊，在交易詳情裡尋找：

<figure><img src="../../.gitbook/assets/image (328).png" alt=""><figcaption></figcaption></figure>

2. 連線錢包 → 建立池子 → 填入 OpenBook 市場 ID。

<figure><img src="../../.gitbook/assets/image (340).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (330).png" alt=""><figcaption></figcaption></figure>

3. 設定兩側數量與啟動時間 → 確認初始化。通常需在錢包中批准**多筆**交易；漏籤會導致失敗。

<figure><img src="../../.gitbook/assets/image (331).png" alt=""><figcaption></figcaption></figure>

4. 儲存 AMM / 池子 ID。開盤時間未到時，介面可能暫時看不到倉位。

### 官方介面移除流動性

1. 在 Raydium「流動性 / Portfolio」中找到自己的倉位。

<figure><img src="../../.gitbook/assets/image (1).avif" alt=""><figcaption></figcaption></figure>

2. 選擇移除，輸入 LP 數量或比例（MAX 為全部）→ 錢包確認。

<figure><img src="../../.gitbook/assets/image (332).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (2).avif" alt=""><figcaption></figcaption></figure>

也可用 GTokenTool [移除流動性](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)（服務費 **0.005 SOL**）。

## 結果與注意事項

* 官方 UI 偶發卡頓屬常見情況；長時間無響應可重新整理、換節點或改用 GTokenTool。
* 「鎖池」在 Solana 上常見做法是[燃燒 LP](../liquidity-management/burn-liquidity.md)或[建立鎖](../lock/create-lock.md)，而非中心化鎖倉平臺那套。

## 常見問題

### Q: 提示 base token freeze authority enabled？

**A:** 先放棄凍結許可權再創池。

### Q: 提示 base lot size is zero？

**A:** 報價側餘額不足或數量過低，請提高報價代幣數量。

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
