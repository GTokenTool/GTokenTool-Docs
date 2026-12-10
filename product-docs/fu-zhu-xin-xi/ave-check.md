---
---

# Ave檢測怎麼才能全綠?

Ave檢測全綠，指的是在Ave安全檢測頁面，沒有任何風險，所有提示都被標註為綠色，如下圖：

<figure><img src="../.gitbook/assets/Snipaste_2026-01-24_14-22-17.png" alt=""><figcaption><p>Ave全綠效果展示</p></figcaption></figure>

## 如何達到Ave檢測全綠的效果？

### 1、標準合約自動全綠 <a href="#id-1-biao-zhun-he-yue-zi-dong-quan-l" id="id-1-biao-zhun-he-yue-zi-dong-quan-l"></a>

通過GTokenTool建立標準合約，可以實現Ave檢測自動全綠，建立地址：[https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)

### 2、分紅合約如何全綠？ <a href="#id-2-fen-hong-he-yue-ru-he-quanl" id="id-2-fen-hong-he-yue-ru-he-quanl"></a>

分紅合約進行Ave檢測時，可能會有白名單、黑名單等相關提示，無須擔心。首先在確定合約稅率無需修改之後，將**合約許可權丟棄**，然後進入Ave電報群找到志願者客服進行復查，即可實現全綠。

* Ave電報群：[https://t.me/ave\_community\_zh](https://t.me/ave_community_zh)
* 相關話術：親愛的管理,你好, 這是合約地址 (你的合約) 已棄權 麻煩複查下 謝謝

如果管理員不搭理你，就意味著需要花錢上審計了。Ave在檢測結果裡，會給代幣加一個“完成審計”的標誌，預設加了審計的都會全綠。就是需要付費，價格100U左右。

<figure><img src="../.gitbook/assets/Snipaste_2026-01-26_16-32-26.png" alt=""><figcaption></figcaption></figure>

### 3、買入稅率顯示100%怎麼解決？

如果你在建立合約的時候，開啟了“手動開盤”的功能，那麼在你開盤之前，買入稅率就是100%，因為其他人無法買入。手動開盤之後，使用非白名單地&#x5740;**（非許可權地址和非營銷地址）**&#x4E70;入幾筆，證明任何人都可以買入。那麼Ave在檢測到這些交易後，會自動下調買入稅率。

### 4、賣出稅率為什麼不準確？ <a href="#id-4-mai-chu-shuilwei-shen-me-bu-zhun-que" id="id-4-mai-chu-shuilwei-shen-me-bu-zhun-que"></a>

在一些分紅合約裡，Ave顯示的賣出稅率會高出實際設定的稅率。導致出現該問題的原因在於，使用者在賣出時會進行分紅，從而將稅率拉高，Ave基於實際賣出的情況，顯示的稅率就會波動起來，經常變化。解決這個問題有兩個辦法：

1、用非白名單地址多賣幾筆，Ave會自動下調賣出稅率。

2、進入Ave電報群找客服志願者申訴，他們在複查後會顯示固定稅率，不會再波動。

3、找Ave上頭像的時候也可以填寫稅率，這個填完之後就是固定的了。

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
