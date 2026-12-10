---
description: 在 Arbitrum 的 Uniswap V3 新增流動性，設定費率、價格區間並確認倉位。
---

# Arbitrum 新增流動性教程

Arbitrum 是以太坊的 Layer 2，Gas 比主網低。Uniswap 在 Arbitrum 上部署的是 V3，這篇用 Uniswap V3 新增一個集中流動性倉位。

## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），並切換到 Arbitrum One。
2. 錢包裡準備 ETH 支付 Arbitrum 上的 Gas，以及要加池的兩種代幣。
3. 確認交易對、費率檔位和價格區間。
4. 帶分紅、轉賬稅等機制的代幣不要在 Uniswap V3 加池，改用 SushiSwap V2。

## 操作步驟

### 1. 連線錢包並開啟 V3 資金池

開啟 [Uniswap 兌換頁](https://app.uniswap.org/swap?chain=arbitrum)，把錢包網路切到 Arbitrum，連線錢包，再開啟 V3 資金池頁面。

<figure><img src="../.gitbook/assets/1 (6).png" alt=""><figcaption><p>連線 Arbitrum 網路</p></figcaption></figure>

### 2. 新建倉位

點「New Position」，選擇要提供流動性的兩個代幣。

<figure><img src="../.gitbook/assets/2 (3).png" alt=""><figcaption><p>新建倉位</p></figcaption></figure>

### 3. 填入價格區間

設定 Min Price 和 Max Price。區間越窄資金效率越高，但價格更容易走出區間。

<figure><img src="../.gitbook/assets/3 (3).png" alt=""><figcaption><p>設定價格區間</p></figcaption></figure>

### 4. 選擇手續費費率

0.05% 適合穩定幣對，0.3% 適合常規資產，1% 適合小眾資產。

<figure><img src="../.gitbook/assets/4 (3).png" alt=""><figcaption><p>選擇費率</p></figcaption></figure>

### 5. 輸入兩邊數量

按頁面提示填入兩種代幣的數量，確認比例和預估的倉位資訊。

<figure><img src="../.gitbook/assets/5 (2).png" alt=""><figcaption><p>輸入數量</p></figcaption></figure>

### 6. 授權並提交

首次使用某個代幣需要先授權，然後在錢包裡確認新增。成功後倉位 NFT 會顯示在資金池頁面。

<figure><img src="../.gitbook/assets/6 (2).png" alt=""><figcaption><p>確認新增</p></figcaption></figure>

撤除流動性在同一個資金池頁面的倉位管理裡操作。

## 結果與注意事項

* Arbitrum 上 Uniswap 只有 V3，沒有 V2；需要 V2 機制時用 SushiSwap V2。
* V3 倉位是 NFT，價格走出區間後會停止賺手續費，可能只剩單邊資產。
* 帶分紅、轉賬稅等機制的代幣不要加 V3，可能無法正常工作。
* 加池、授權、撤池都要付 Arbitrum 上的 Gas；提交前核對網路和合約地址。

## 常見問題

### Q: Arbitrum 上為什麼沒有 Uniswap V2？

**A:** Uniswap 在 Arbitrum 只部署了 V3。需要 V2 的加池方式時，用 SushiSwap V2 等支援 V2 的 DEX。

### Q: 價格區間怎麼設？

**A:** 按你對價格的判斷設定。區間越窄資金效率越高，但價格走出區間後停止賺費；區間越寬越省心，但資金效率低。

### Q: 撤池後 NFT 還在嗎？

**A:** V3 倉位 NFT 可能仍保留，但會顯示為非活躍，不再產生手續費。

### Q: 帶分紅代幣能加嗎？

**A:** 不建議。Uniswap V3 只適合標準幣；帶機制的代幣應使用 V2 池子。

## 連線 GTokenTool

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/GTokenTool/GTokenTool-Docs)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
