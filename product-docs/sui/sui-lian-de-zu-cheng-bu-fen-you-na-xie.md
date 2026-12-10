---
description: Sui 鏈的組成部分：區塊鏈、代幣、共識與網路。
---

# Sui鏈的組成部分有哪些

Sui 的發音為 `swē`，源自日語中表示水元素的詞彙，這種影響體現在區塊鏈名稱、代幣（SUI 與 MIST）以及品牌形象中。本文介紹 Sui 平臺的幾個核心組成部分，幫助新手快速建立整體認知。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 主要內容

在本文件中，提到 Sui 時指的是構成該區塊鏈系統的所有部分：區塊鏈本身、各種網路（例如 Mainnet）、鏈上活動（交易與物件）、驗證活動的分散式實體（驗證器）以及執行交易的全節點。

### Sui 區塊鏈

Sui 是 Layer 1 區塊鏈，在自己的網路上使用本地代幣 SUI 完成交易的一致性驗證。以太坊（ETH）和比特幣（BTC）也是 Layer 1；Polygon（MATIC）這類依賴 Layer 1 基礎設施的屬於 Layer 2。

### SUI 代幣

Sui 的本地代幣是 SUI。鏈上交易通常涉及很小一部分 SUI，為了方便計價，Sui 提供 MIST：**1 SUI = 100,000,000 MIST**。處理與儲存交易需要消耗 Gas，用 SUI（或 MIST）支付。

### 委託權益證明共識

Sui 採用委託權益證明（DPoS）驗證交易。驗證器需要在主網持有一定數量的 SUI（自有資金或與 Sui 基金會合作），以此證明其對網路安全的責任，同時避免像早期區塊鏈那樣消耗大量能源。

### Sui 網路

Sui 有多個用途不同的網路：

* **Mainnet：**&#x5904;理生產交易的網路，真實交易與資產都在主網進行。
* **Testnet：**&#x5206;階段網路，用於質量保證，開發者在正式上線前測試程式碼。
* **Devnet：**&#x66F4;不穩定的開發網路，用於試驗最新功能。
* **Localnet：**&#x5728;本地計算機執行 Sui 網路，適合受控環境下的開發除錯。

## 要點總結

* Sui 是 Layer 1 公鏈，原生代幣為 SUI，最小單位為 MIST（1 SUI = 1 億 MIST）。
* 鏈上操作需要支付 Gas，測試請使用 Testnet / Devnet，真實資產只在 Mainnet。
* 發幣、批次轉賬等實際操作請參考對應教程，本頁只做概念說明。

## 常見問題

### Q: SUI 和 MIST 是什麼關係？

**A:** MIST 是 SUI 的最小單位，1 SUI 等於 100,000,000 MIST。

### Q: 測試網的 SUI 有價值嗎？

**A:** 沒有。Testnet / Devnet 的 SUI 僅用於測試，不能在主網使用。

### Q: 新手應該用哪個網路？

**A:** 真實操作使用 Mainnet；學習與測試使用 Testnet 或 Devnet，避免在主網誤操作。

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
