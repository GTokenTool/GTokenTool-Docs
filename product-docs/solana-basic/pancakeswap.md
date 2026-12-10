---
description: 在 PancakeSwap 新增或撤除 V2 流動性，包含連線錢包、選交易對、授權與撤池步驟。
---

# PancakeSwap 新增 / 移除流動性教程

PancakeSwap 是 BSC 上最常用的 DEX。這篇按 V2 的標準流程，把代幣和 BNB、USDT 等底池幣組成交易對並新增流動性；撤池也在同一個流動性頁面完成。

## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），並切換到 BSC。
2. 錢包裡準備少量 BNB 支付 Gas，以及要加池的兩種代幣。
3. 代幣合約地址。避免選到同名假幣。
4. 想好初始價格：V2 池子按兩邊存入數量的比例定價。
5. 帶轉賬稅、分紅或單地址限制的代幣只能加 V2，不要加 V3。

## 操作步驟

### 1. 連線錢包

訪問 PancakeSwap：[https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc)，點右上角連線錢包。

<figure><img src="../.gitbook/assets/1 (1).jpg" alt=""><figcaption><p>開啟 PancakeSwap</p></figcaption></figure>

選擇 MetaMask 並在錢包裡確認。

<figure><img src="../.gitbook/assets/2 (1).jpg" alt=""><figcaption><p>選擇錢包</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).jpg" alt=""><figcaption><p>連線成功</p></figcaption></figure>

### 2. 開啟流動性頁面並選擇 V2

在選單裡找到「賺取」→「農場 / 流動性」，或直接開啟 [流動性持倉頁](https://pancakeswap.finance/liquidity/positions)。

<figure><img src="../.gitbook/assets/4 (1).jpg" alt=""><figcaption><p>進入流動性</p></figcaption></figure>

<figure><img src="../.gitbook/assets/5.jpg" alt=""><figcaption><p>流動性持倉頁</p></figcaption></figure>

點「新增流動性」。

<figure><img src="../.gitbook/assets/6.jpg" alt=""><figcaption><p>新增流動性</p></figcaption></figure>

### 3. 選擇交易對

選擇兩個代幣：一般左邊選 BNB 或 USDT，右邊選你自己的代幣。

<figure><img src="../.gitbook/assets/7.jpg" alt=""><figcaption><p>選擇交易對</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (1).jpg" alt=""><figcaption><p>搜尋自己的代幣</p></figcaption></figure>

選擇好交易對後，務必選擇「新增 V2 流動性」。V3 只適合標準幣，帶機制的代幣必須加 V2。

<figure><img src="../.gitbook/assets/9.jpg" alt=""><figcaption><p>選擇 V2</p></figcaption></figure>

### 4. 輸入數量、授權並新增

按你的規劃填寫兩邊代幣數量。兩個數量的比例就是初始價格：例如 1000 USDT + 1000 個代幣，說明上線價格為 1U。

<figure><img src="../.gitbook/assets/13.jpg" alt=""><figcaption><p>輸入兩邊數量</p></figcaption></figure>

依次授權 USDT 和你的代幣。

<figure><img src="../.gitbook/assets/12.jpg" alt=""><figcaption><p>授權代幣</p></figcaption></figure>

授權成功後點「新增」，在錢包裡確認。完成後回到流動性頁面就能看到池子資訊。

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>新增完成</p></figcaption></figure>

### 5. 撤除流動性（撤池子）

在流動性頁面找到自己的倉位，點「管理此幣對」。

<figure><img src="../.gitbook/assets/15.jpg" alt=""><figcaption><p>管理倉位</p></figcaption></figure>

點「移除」。

<figure><img src="../.gitbook/assets/16.jpg" alt=""><figcaption><p>移除流動性</p></figcaption></figure>

選擇撤出比例：50% 撤一半，`最大` 撤 100%。

<figure><img src="../.gitbook/assets/17.jpg" alt=""><figcaption><p>選擇撤出比例</p></figcaption></figure>

點選授權，在錢包裡批准。

<figure><img src="../.gitbook/assets/18.jpg" alt=""><figcaption><p>授權</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>錢包確認</p></figcaption></figure>

再點「移除」，逐步確認交易，就能把流動性撤出。回到流動性頁面後，倉位會消失。

<figure><img src="../.gitbook/assets/20.jpg" alt=""><figcaption><p>確認移除</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>等待上鍊</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>完成</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>錢包確認</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>倉位已撤出</p></figcaption></figure>

## 結果與注意事項

* 加池成功後你會拿到 LP 代幣，按份額賺取該交易對的手續費。
* 撤池只能撤自己的份額，撤不走別人加的流動性。
* 不要直接把代幣轉到池子地址，想加池只能用「新增流動性」。
* 池子越大交易越順暢。薄餅單筆交易通常不能超過池子儲備的 25%，池子太小時容易出現「流動性不足」。
* 帶轉賬稅、分紅或回撥的代幣只能加 V2；加 V3 可能無法正常工作。

## 常見問題

### Q: 第一次加池要加多少幣？

**A:** 沒有硬性要求，按代幣經濟學和價格規劃決定。一般建議池子不低於 300U 或 1 個 BNB，交易會更順暢。

### Q: 提示流動性不足是什麼意思？

**A:** 池子太小，單筆交易數量超過了池子能承受的比例。減小金額，或繼續加池把池子做大。

### Q: 撤池能把別人的流動性也撤走嗎？

**A:** 不能。只能撤出自己持有的 LP 份額；池子裡其他人的部分不受影響。

### Q: 能直接往池子地址轉幣嗎？

**A:** 不能。直接轉賬會被套利機器人利用，正確做法是在薄餅裡「新增流動性」。

### Q: V2 和 V3 怎麼選？

**A:** 帶轉賬稅、分紅或其它機制的代幣只能加 V2；V3 目前只適合標準幣。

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
