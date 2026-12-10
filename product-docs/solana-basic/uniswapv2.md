---
description: 在 Uniswap V2 建立或新增流動性，設定兩邊數量、授權並確認。
---

# Uniswap V2 新增 / 移除流動性教程

Uniswap V2 用自動做市商（AMM）模式：把兩種代幣按比例存入池子，拿到 LP 代幣並賺取交易手續費。帶分紅、轉賬稅等機制的代幣，一般要加 V2 池子。

## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），並切換到以太坊。
2. 錢包裡準備 ETH 支付 Gas，以及要加池的兩種代幣。
3. 代幣合約地址與底池幣（ETH 或 USDT 等標準幣）。
4. 想好兩邊數量和初始價格。

## 操作步驟

### 1. 開啟 Uniswap 加池頁面並連線錢包

開啟：[https://app.uniswap.org/pool](https://app.uniswap.org/pool)

點「資金池」，再連線錢包。

<figure><img src="../.gitbook/assets/QQ20250110-143408.png" alt=""><figcaption><p>開啟資金池頁面</p></figcaption></figure>

<figure><img src="../.gitbook/assets/2 (37).png" alt=""><figcaption><p>連線錢包</p></figcaption></figure>

### 2. 選擇 V2 資金池

<figure><img src="../.gitbook/assets/3 (33).png" alt=""><figcaption><p>選擇 V2</p></figcaption></figure>

### 3. 建立資金池或新增 V2 流動性

開啟 V2 頁面後，可以看到已新增的流動性；沒有的話會顯示「未找到流動性」。

<figure><img src="../.gitbook/assets/4 (28).png" alt=""><figcaption><p>建立配對或新增 V2 流動性</p></figcaption></figure>

* **建立配對**：新建一個交易對，第一次加池選這個。
* **匯入資金池**：匯入已有的池子。
* **新增 V2 流動性**：已有池子時繼續增加流動性。

### 4. 選擇代幣並設定價格比例

通過合約地址查詢代幣，並與 ETH（或其它底池幣）配對。

<figure><img src="../.gitbook/assets/5 (26).png" alt=""><figcaption><p>按合約地址選擇代幣</p></figcaption></figure>

輸入兩邊數量。比例決定初始價格。

<figure><img src="../.gitbook/assets/6 (25).png" alt=""><figcaption><p>輸入兩邊數量</p></figcaption></figure>

### 5. 授權並確認

點「批准」，在錢包裡確認授權；再點「供應」，在錢包裡確認加池。兩步都完成後，LP 代幣會進入你的錢包。

## 結果與注意事項

* 加池成功後你會拿到 LP 代幣，按份額賺取該交易對的手續費。
* 第一次為某個代幣加池需要授權；後續新增同一代幣一般不用重複授權。
* 撤池按當前比例取回兩種代幣，數量可能和存入時不同，可能出現無常損失。
* 池子不存在時，第一次加池會建立交易對；提交前核對比例和初始價格。
* 每一步都要付 Gas，提交前在錢包裡核對金額和合約地址。

## 常見問題

### Q: 什麼是流動資金池？

**A:** 鎖定在智慧合約裡的兩種代幣，交易者用它們買賣，流動性提供者按份額賺手續費。

### Q: Uniswap V2 和 V3 有什麼區別？

**A:** V2 用全價格區間，任何標準幣都能加；V3 用集中流動性，只適合標準幣，帶機制的代幣應加 V2。

### Q: 加池後資產怎麼變化？

**A:** 兩種代幣會進入池子，你拿到 LP 代幣。價值隨價格波動，贖回時按比例取回兩邊資產，可能有無常損失。

### Q: 池子流動性怎麼計算？

**A:** V2 用 `x × y = k`。兩邊儲備的乘積保持常數，交易會改變兩邊比例和價格。

### Q: 加池後能隨時退出嗎？

**A:** 可以。撤池沒有平臺費，只付 Gas；按當前比例贖回兩種代幣。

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
