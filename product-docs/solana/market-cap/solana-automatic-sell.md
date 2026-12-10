---
hidden: true
---

# 📤 Solana自動賣教程

## 準備事項

1. 一臺電腦或者一部手機
2. Solana 錢包（[幻影錢包Phantom安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)）
3. 要進行批次交易的錢包私鑰
4. 批次交易所需代幣
5. 一些 SOL 用於支付交易 GAS

## 注意事項

1. 機器人為`單路由`模式：即，SOL的池子，只能用SOL交易。
2. 機器人支援所有池子型別。
3. 剛開盤專案價格不穩定，往往需要`提高滑點`才能交易成功。
4. 交易失敗的大部分原因都是這幾種：餘額不夠（檢視引數是否填寫錯誤）、交易過期（節點速度慢）、沒有按照流程操作（比如沒查池子就開始交易）、礦工費較低（可以增加礦工費）。
5. 你的私鑰不會儲存在平臺上，所有操作都是基於前端執行的，請放心使用。如果你比較擔心，可以使用新的錢包操作。

## Solana自動賣操作流程

### 1. 連線錢包

進入Solana自動賣頁面：[https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell)，右上角點選連線錢包並選擇 Main 網路。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. 輸入要進行批次交易的幣種

通過輸入代幣合約來對代幣進行搜尋,並選擇目標代幣。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

之後選擇對應的基礎代幣。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. 檢視交易池id

選擇完代幣之後滑動到螢幕最下方的日誌，檢視當前的交易池id，以及當前價格。點選`清空日誌`則可以將日誌資訊清除，清除日誌後若想再次確認交易池id，可點選`查池子`按鈕。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. 設定相關配置引數

**交易模式：**&#x5148;買再賣；只賣不買。

**金額：**&#x6709;四種方式可以選擇。

* 全部：一次性買入所有代幣，無視價格與滑點。
* 隨機：根據設定的金額範圍，隨機買入代幣。
* 固定：按照固定數額的 SOL 買入。
* 隨機百分比：根據設定的百分比範圍，隨機買入代幣。

**賣出數量（%）：**&#x5356;出金額的百分比。

**價格變動（%）：**&#x8BBE;置賣出時的價格。<mark style="color:purple;">先買再賣</mark>：若價格變動百分比是2%，在價格為100的時候買的，那麼它就會在價格為102的時候賣出。<mark style="color:purple;">只賣不買</mark>：若價格變動百分比是2%，當前價格為100，賣出時的價格就是102，所有錢包會在102的時候賣出。<mark style="color:purple;">若在設定的賣出時間內未達到這個價格，會以到達賣出時間時的價格賣出。</mark>

**賣出時間：**&#x6BCF;次買入後執行賣出操作的間隔時間，以秒為單位。

**執行間隔：**&#x6BCF;個錢包之間的執行間隔時間，以秒為單位。

**滑點：**&#x6BCF;筆交易所能接受的最大磨損成本。剛上線的代幣，滑點要高一點。

**RPC：**&#x9ED8;認的節點是公共的，交易速度較慢，需要提高交易速度的可輸入自己的rpc節點。

**PUMP無法查池子**：PUMP無法查池子時開啟這個選項。

**自動選擇DEX**：清楚DEX時，可以自己手動選擇DEX。不清楚DEX時，可以開啟這個選項。<mark style="color:purple;">若手動選擇DEX交易不成功，請切換到自動選擇DEX再次交易。</mark>

**Gas：**&#x4E00;定程度上決定了你的交易速度，礦工費給的越多，原則上交易速度相對越快。

* 預設：額外支出500000 gas，大概是0.000175 SOL左右。
* 快速：額外支出1000000 gas，大概是0.00035 SOL左右。
* 其他：可以自己輸入自定義gas費。

{% hint style="warning" %}
如果我們的節點不符合您所需執行緒的要求，請購買專用節點。

如果您點選“停止”但執行緒未停止，請多點選幾次以停止它。如果您選擇全部賣出，它將自動停止。
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. 匯入批次錢包，設定引數

匯入批次錢包，查詢錢包餘額，點選`重新整理錢包`可重新整理錢包的餘額，點選`刪除`操作按鈕可刪除錢包,點選賣出可操作單個錢包賣出。填寫`價格變動`和`賣出時間`。<mark style="color:purple;">若上面有設定也可不設定，此時所有錢包統一為上面設定的引數，也可以單獨設定每個錢包的引數。</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. 開始批次交易

可即時檢視交易日誌。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | 建立代幣、批次空投和做市機器人等Solana工具集**_](https://sol.gtokentool.com)

**安全、開源，給Solana使用者帶來最便利的一站式體驗。**



GTokenTool社群:

Telegram：[**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter:  [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook：[**https://docs.gtokentool.com/tw/**](https://docs.gtokentool.com/tw/)

Github：[**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube：[**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。以上資訊內容僅供參考，GTokenTool對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。請謹慎投資。</mark>_
