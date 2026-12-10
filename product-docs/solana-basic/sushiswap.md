---
description: 在 SushiSwap 新增或移除流動性，包含選交易對、費率、授權與撤池。
---

# SushiSwap 新增 / 移除流動性教程

SushiSwap 是基於自動做市商（AMM）的去中心化交易所，頁面把新增和撤除流動性放在同一個資金池入口。這篇按 V2 風格倉位走完整流程。

## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)）。
2. 錢包裡準備原生幣支付 Gas，以及要加池的兩種代幣。
3. 確認網路和交易對。SushiSwap 在多條鏈都有部署，切錯網路會找不到池子。
4. 代幣合約地址與底池幣，避免選到同名假幣。

## 操作步驟

### 1. 開啟資金池並連線錢包

訪問 [https://www.sushi.com/pools](https://www.sushi.com/pools)，點 `Create Position`，並連線錢包。

<figure><img src="../.gitbook/assets/1 (45).png" alt=""><figcaption><p>開啟 SushiSwap 資金池</p></figcaption></figure>

### 2. 選擇網路與交易對

確認右上角網路正確，然後選擇要新增流動性的兩個代幣。

<figure><img src="../.gitbook/assets/2 (39).png" alt=""><figcaption><p>選擇網路與交易對</p></figcaption></figure>

### 3. 選擇手續費和價格區間

按資產型別選擇費率，並設定價格區間。

<figure><img src="../.gitbook/assets/3 (35).png" alt=""><figcaption><p>選擇費率與區間</p></figcaption></figure>

### 4. 輸入流動性數量並授權

填寫兩邊數量，按頁面提示完成授權。

<figure><img src="../.gitbook/assets/4 (30).png" alt=""><figcaption><p>輸入數量並授權</p></figcaption></figure>

### 5. 預覽並確認

點 `Preview` 檢視明細。

<figure><img src="../.gitbook/assets/5 (28).png" alt=""><figcaption><p>預覽</p></figcaption></figure>

確認後點 `Add Liquidity`，在錢包裡確認交易。完成後 LP 代幣會進入錢包。

<figure><img src="../.gitbook/assets/6 (27).png" alt=""><figcaption><p>新增流動性</p></figcaption></figure>

### 6. 撤除流動性

點 `Pools` → `My Positions`，找到倉位並開啟。

<figure><img src="../.gitbook/assets/7 (20).png" alt=""><figcaption><p>我的倉位</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (15).png" alt=""><figcaption><p>倉位詳情</p></figcaption></figure>

點 `Decrease Liquidity`。

<figure><img src="../.gitbook/assets/9 (13).png" alt=""><figcaption><p>減少流動性</p></figcaption></figure>

填寫撤出數量，點 `Remove`，在錢包裡確認。

<figure><img src="../.gitbook/assets/10 (9).png" alt=""><figcaption><p>確認撤出</p></figcaption></figure>

## 結果與注意事項

* 加池成功後拿到 LP 代幣，按份額賺取該交易對的手續費。
* 撤池只能撤自己的份額，不能撤走別人的流動性。
* 首次加池或撤池通常需要授權，之後一般不用重複授權。
* 帶轉賬稅、分紅或回撥的代幣，按 V2 方式加池，不要選 V3 區間倉位。
* 每一步都要付 Gas，提交前核對網路和合約地址。

## 常見問題

### Q: SushiSwap 支援哪些鏈？

**A:** SushiSwap 在多條 EVM 鏈都有部署。新增流動性前先確認右上角網路與代幣所在鏈一致。

### Q: 撤池拿回來的數量和存入時一樣嗎？

**A:** 不一樣。按當前比例取回兩種代幣，數量會隨價格和手續費收益變化，可能出現無常損失。

### Q: 加池後能隨時撤嗎？

**A:** 可以，撤池沒有平臺費，只付 Gas。

### Q: 為什麼找不到自己的倉位？

**A:** 先確認錢包地址、網路和資金池頁面是否正確；換錯網路或換錯錢包都看不到倉位。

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
