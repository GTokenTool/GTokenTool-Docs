---
description: 在 Uniswap V3 集中流動性裡新增或移除倉位，設定費率與價格區間。
---

# Uniswap V3 新增 / 移除流動性教程

Uniswap V3 使用「集中流動性」：你可以只在某個價格區間內提供流動性，資金效率比 V2 高，但價格走出區間後會停止賺手續費。帶分紅、轉賬稅等機制的代幣只能加 V2，不要加 V3。

## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），並切換到對應網路。
2. 錢包裡準備原生幣支付 Gas，以及要加池的兩種代幣。
3. 確認交易對、費率檔位和價格區間。
4. 帶機制的代幣（分紅、轉賬稅等）不要在 V3 加池。

## 操作步驟

### 1. 開啟資金池，新建倉位

點「資金池」→「+ New Position」，選擇兩個代幣。

<figure><img src="../.gitbook/assets/1 (44).png" alt=""><figcaption><p>新建 V3 倉位</p></figcaption></figure>

### 2. 選擇手續費費率

0.05% 適合穩定幣對，0.3% 適合常規資產，1% 適合小眾資產。費率越高，單筆手續費收入越高，但成交可能更少。

### 3. 設定價格區間

Min Price 是最低價，Max Price 是最高價，Current Price 是當前成交價。價格區間越窄，資金效率越高，但越容易走出區間停止賺費。

<figure><img src="../.gitbook/assets/2 (38).png" alt=""><figcaption><p>設定價格區間</p></figcaption></figure>

### 4. 輸入數量並授權

第一次提供某幣種流動性需要先授權。以 USDT 為例，點「Approve USDT」，授權成功後再點「Add」。

<figure><img src="../.gitbook/assets/3 (34).png" alt=""><figcaption><p>授權並輸入數量</p></figcaption></figure>

### 5. 確認新增

再次點「Add」確認，等待交易上鍊。成功後可以在資金池頁面看到倉位。

<figure><img src="../.gitbook/assets/4 (29).png" alt=""><figcaption><p>確認新增流動性</p></figcaption></figure>

### 6. 檢視倉位憑證

點「In range」可以檢視代表該倉位的 NFT。它會顯示交易對、費率、ID 和價格區間。

<figure><img src="../.gitbook/assets/5 (27).png" alt=""><figcaption><p>V3 倉位 NFT</p></figcaption></figure>

### 7. 移除流動性

在資金池頁面點「Remove Liquidity」，輸入要撤出的數量；全部撤出點 `Max`，再點「Remove」。

<figure><img src="../.gitbook/assets/6 (26).png" alt=""><figcaption><p>移除流動性</p></figcaption></figure>

再次確認後等待上鍊。撤出後倉位 NFT 仍會保留，但在 Uniswap 上會顯示為 Inactive（非活躍）。

<figure><img src="../.gitbook/assets/7 (19).png" alt=""><figcaption><p>確認移除</p></figcaption></figure>

## 結果與注意事項

* V3 倉位是一個 NFT，代表你在某個價格區間的流動性；撤出後 NFT 仍可能保留，但狀態變為非活躍。
* V3 不支援 LP 分紅、持幣分紅等複雜合約，只支援標準幣；帶機制的代幣必須加 V2。
* 價格走出區間後倉位停止賺手續費，可能只剩單邊資產，需要主動調整區間。
* V3 池子不容易像 V2 那樣在第三方鎖倉平臺鎖定，做長期流動性承諾前先確認。
* Arbitrum 上 Uniswap 只有 V3；需要 V2 機制時用 SushiSwap V2。

## 常見問題

### Q: V3 和 V2 怎麼選？

**A:** 標準幣、想提高資金效率，用 V3；帶分紅、轉賬稅或其它機制的代幣，用 V2。

### Q: 價格區間設窄一點是不是更好？

**A:** 區間越窄，資金效率越高，但價格越容易走出區間停止賺費。按自己的價格判斷設定，不要只看最高收益。

### Q: 撤出後為什麼還看到倉位 NFT？

**A:** V3 的倉位是 NFT。撤出流動性後 NFT 可能仍保留，但在 Uniswap 上會標記為非活躍，不再產生手續費。

### Q: V3 池子能鎖倉嗎？

**A:** 第三方鎖倉平臺對 V3 的支援有限。需要長期鎖倉承諾時，先用 V2 建池，再使用鎖倉工具。

### Q: 為什麼帶分紅代幣不能加 V3？

**A:** V3 只支援標準 ERC-20，分紅、轉賬稅等機制在 V3 池子中可能無法正常工作，甚至導致交易失敗。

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
