---
description: 在 Uniswap V2 為代幣交易對新增流動性
---

# Uniswap新增流動性教程

Uniswap 是以太坊上最常用的去中心化交易所。這篇按 Uniswap V2 的標準流程，把代幣和 ETH（或其他代幣）組成交易對並新增流動性。

## 準備事項

1. 一個 EVM 錢包（如 MetaMask），並準備好要新增的兩種資產。
2. 錢包裡有足夠的 ETH 支付 Gas。
3. 確認代幣合約地址，避免選到同名假幣。
4. Uniswap V2 的流動性頁面。

## 操作步驟

### 1. 開啟 Uniswap 建立流動性頁面，連線錢包

[點選進入 Uniswap 新增流動性頁面](https://app.uniswap.org/positions/create/v2)

開啟後點擊右上角連線錢包。

<figure><img src=".gitbook/assets/image (404).png" alt=""><figcaption><p>開啟 Uniswap</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (395).png" alt=""><figcaption><p>連線錢包</p></figcaption></figure>

### 2. 選擇 V2

V2 是 Uniswap 的老版本，介面和操作都比較簡單，適合第一次新增流動性。

### 3. 輸入交易對地址

分別選擇或貼上兩種代幣的合約地址，組成要提供流動性的交易對。

### 4. 輸入需要新增的數量

按頁面提示輸入兩種代幣的數量，系統會按當前池子比例計算另一邊需要多少。

### 5. 審查並建立

點選「審查」，確認無誤後點擊「建立」，最後在錢包裡確認交易。

<figure><img src=".gitbook/assets/image (403).png" alt="" width="375"><figcaption><p>輸入數量</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>錢包確認</p></figcaption></figure>

## 結果與注意事項

* 新增成功後你會獲得 LP Token，並按比例賺取該交易對的手續費。
* 首次為某個代幣新增流動性，通常需要先做一次授權（Approve），再確認新增。
* 贖回時按當前比例取回兩種代幣，數量可能和存入時不同，這就是無常損失。
* 每一步都要支付 Gas；提交前先在錢包裡核對金額和合約地址。

## 常見問題

### Q: 新增流動性後，我的資產會如何變化？

**A:** 你會獲得 LP Token，同時按比例賺取該交易對的交易手續費（通常 0.3%）。收益會自動累積到流動性池中，贖回時一併提取。

### Q: 為什麼新增流動性按鈕是灰色的？

**A:** 可能原因：

* 未連線錢包（如 MetaMask）。
* 代幣餘額不足。
* 未授權合約使用代幣。
* 輸入數量為 0 或無效。

### Q: 為什麼贖回的代幣數量比存入時少？

**A:** 可能是由於無常損失或代幣價格波動。若一種代幣價格大幅上漲，贖回時會獲得更多貶值代幣和更少升值代幣。

### Q: 新增流動性後可以隨時退出嗎？

**A:** 可以，但需支付 Gas 費。退出時按當前比例贖回兩種代幣（可能包含累積的手續費收益）。

### Q: 為什麼交易對中一個代幣顯示「-」？

**A:** 可能是新代幣或缺乏流動性。需謹慎參與，此類池可能存在極高風險。

## 連線 GTokenTool

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/GTokenTool/GTokenTool-Docs)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
