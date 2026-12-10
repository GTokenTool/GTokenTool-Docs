---
description: Pump.fun 市值管理機器人完整步驟
hidden: true
---

# Pump.fun市值管理機器人教程

Pump fun市值機器人，是一個支援pump.fun內盤自動交易、批次交易的機器人系統，可以按照設定好的目標價格進行買賣。松管理多個賬戶，高效執行批次交易，降低交易成本和時間，最佳化資金使用效率。

## 影片演示

{% embed url="https://youtu.be/wwexq1wDYP0" %}
影片教程
{% endembed %}

使用pump fun市值機器人批次交易工具，輕鬆管理多個賬戶，高效執行批次交易，降低交易成本和時間，最佳化資金使用效率。

## 準備事項

1. 一臺電腦或者一部手機
2. Solana 錢包（[幻影錢包Phantom安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)）
3. 要進行批次交易的錢包私鑰
4. 批次交易所需代幣
5. 一些 SOL 用於支付交易 GAS

## 注意事項

1. 機器人為`單路由`模式：即，SOL的池子，只能用SOL交易。
2. 機器人目前支援pump池子。
3. 剛開盤專案價格不穩定，往往需要`提高滑點`才能交易成功
4. 交易失敗的大部分原因都是這幾種：餘額不夠（檢視引數是否填寫錯誤）、交易過期（節點速度慢）、沒有按照流程操作（比如沒查池子就開始交易）、礦工費較低（可以增加礦工費）。
5. 你的私鑰不會儲存在平臺上，所有操作都是基於前端執行的，請放心使用。如果你比較擔心，可以使用新的錢包操作。

## Pump.fun市值管理機器人教程

### 1. 連線錢包

進入Pump.fun市值管理機器人頁面：[https://sol.gtokentool.com/zh-CN/market/pumpMarket](https://sol.gtokentool.com/zh-CN/market/pumpMarket)，右上角點選連線錢包並選擇 Main 網路。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-33-41.png" alt=""><figcaption></figcaption></figure>

### 2. 輸入要進行批次交易的幣種

通過輸入代幣合約來對代幣進行搜尋，並選擇目標代幣。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-36-33.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-13.png" alt=""><figcaption></figcaption></figure>

### 3. 檢視交易池代幣的當前價格

選擇完代幣之後滑動到螢幕最下方的日誌，檢視當前的交易池代幣的當前價格。點選`清空日誌`則可以將日誌資訊清除，清除日誌後若想再次確認交易池代幣的當前價格，可點選`查池子`按鈕。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-38-28.png" alt=""><figcaption></figcaption></figure>

### 4. 匯入批次錢包

匯入批次錢包，查詢錢包餘額，點選`重新整理錢包`可重新整理錢包的餘額。點選`全部刪除`可刪除全部錢包。勾選錢包後，點選`全部賣出`可直接賣出所選錢包內的全部目標代幣。點選`刪除`操作按鈕可單獨刪除錢包。點選`賣出`即可賣出對應錢包內的全部目標代幣。點選目標代幣旁邊的重新整理圖示可重新整理錢包內目標代幣餘額。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-39-42.png" alt=""><figcaption></figcaption></figure>

### 5. 設定相關配置引數

**交易模式：**&#x62C9;盤→買入代幣；砸盤→賣出代幣；刷交易量→隨機買入和賣出。

**目標價格：**&#x62C9;盤模式下，<mark style="color:purple;">目標價格要高於當前代幣價格</mark>。砸盤模式下，<mark style="color:purple;">目標價格要低於當前代幣價格</mark>。

**金額：**&#x5728;拉盤模式下，這裡的金額就是你所花費的SOL數量。在砸盤模式下，這裡的金額就是你要出售的代幣數量。

* **全部：**&#x4E00;次性賣出所有代幣，無視價格與滑點。
* **隨機：**&#x6839;據設定的金額範圍，隨機買入/賣出代幣。
* **固定：**&#x6309;照固定數額的SOL買入，或者按照固定數量的代幣進行賣出。

**買入機率（%）：**&#x5237;交易量模式下，執行買入代幣操作的機率。

**賣出機率（%）：**&#x5237;交易量模式下，執行賣出代幣操作的機率。

**買入金額：**&#x4E70;入代幣的金額範圍。

**賣出金額百分比（%）：**&#x5356;出代幣的百分比。

**賣出代幣最小閾值：**&#x76EE;標代幣還剩多少就不會賣出只會買入。

**執行間隔：**&#x6BCF;次買入或者賣出之間的執行間隔時間，以秒為單位。

**滑點：**&#x6BCF;筆交易所能接受的最大磨損成本。剛上線的代幣，滑點要高一點。

**Gas：**&#x4E00;定程度上決定了你的交易速度，礦工費給的越多，原則上交易速度相對越快。

* 預設：額外支出500000 gas，大概是0.000175 SOL左右。
* 快速：額外支出1000000 gas，大概是0.00035 SOL左右。
* 其他：可以自己輸入自定義gas費。

**刷單輪數：**&#x8BBE;置交易次數。<mark style="color:purple;">若設定了這個，則到指定次數會自動停止交易，無需手動停止。</mark>所有錢包執行一遍為一輪。

**多執行緒：**&#x5F00;啟多執行緒後，錢包之間存在競爭關係，新錢包交易失敗是正常的，刷一輪後就好了。

{% hint style="warning" %}
如果我們的節點不符合你所需執行緒的要求，請購買私人節點。

如果點選停止執行緒未停下，則多點幾次停止，選擇全部砸盤會自動停止。
{% endhint %}

**拉盤模式引數展示：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-41-57.png" alt=""><figcaption></figcaption></figure>

**砸盤模式引數展示：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-49-31.png" alt=""><figcaption></figcaption></figure>

**刷交易量模式引數展示：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-51-18.png" alt=""><figcaption></figcaption></figure>

### 6. 開始批次交易

勾選錢包後，點選`開始`，即可開始交易。可即時檢視交易日誌。交易結束後，可以點選日誌裡的`檢視雜湊`，複製雜湊前往[區塊鏈瀏覽器](https://solscan.io/)檢視交易記錄，也可以點選目標代幣旁邊的重新整理圖示檢視交易是否成功。

**以拉盤模式為例：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-47-29.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**注意**：該機器人主要是交易PUMP內盤幣，如果已經發射上了Raydium，請使用另一款機器人，並選擇Raydium AMM。
{% endhint %}

## 常見問題 FAQ

### Q: 為什麼查不到我的池子？

**A:** 目前機器人不支援Token2022的代幣，該型別的代幣可能無法查到池子。

### Q: 匯入多個地址進行防夾刷量，次數是單地址次數還是總次數？

**A:** 次數是所有地址的總次數。每個地址買+賣一筆，即為一次。所有錢包輪循進行刷量，直到總次數達到設定值。

### Q: 這個機器人能衝土狗嗎？

**A:** 市值管理機器人是為了專案方控盤用的，不是用來開盤衝土狗的。儘管可以用它來進行交易，但是並不會像市面上的PEPE BOT一樣可以快速買入賣出，暫時沒有這個功能。

### Q: 最多可以匯入多少錢包？

**A:** 為了確保操作的穩定性和流暢性，一次性匯入的錢包數量最好低於100個。

### Q: 平臺會拿到你的私鑰嗎？

**A:** 絕對不可能，你的私鑰不會儲存在平臺上，所有操作都是基於前端執行的，請放心使用。如果你比較擔心，可以使用新的錢包操作。

[_**GTokenTool | 建立代幣、批次空投和做市機器人等Solana工具集**_](https://sol.gtokentool.com)

**安全、開源，給Solana使用者帶來最便利的一站式體驗。**

GTokenTool社群:

Telegram：[**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook：[**https://docs.gtokentool.com/tw/**](https://docs.gtokentool.com/tw/)

Github：[**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube：[**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。以上資訊內容僅供參考，GTokenTool對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。請謹慎投資。</mark>_
