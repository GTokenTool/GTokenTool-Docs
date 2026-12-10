---
description: 完全免費，高效便捷的一站式工具，支援同時查詢多個錢包地址餘額並匯出，提升操作效率，適合個人及團隊管理大規模資產。
---

# 批次檢查錢包餘額

**GTokenTool**的 **批次查詢錢包餘額工具**是一款高效的鏈上資產管理利器，旨在實現多地址資產狀況的一鍵快速核驗。該工具支援**海量地址同步查詢、原生及代幣餘額全覆蓋、資料即時更新匯出**等特點。其優勢在於無需手動逐個檢視，極大地提升了資產盤點效率與準確性。特別適用於擁有多賬戶體系的 **Web3 投資者、空投獵人及機構管理團隊**，是實現資產全域性監控、最佳化資金排程的必備工具。

## 準備事項

* 準備要查詢的錢包地址列表，一行一個。
* 確認網路；工具只讀，不會發起交易。

## 操作步驟

### 1. 貼上地址並選擇查詢物件

開啟 [批次檢查餘額](https://gtokentool.com/batchCheckBalance?chainId=56)，把地址貼上到列表裡，支援換行、逗號、分號或空格分隔，重複地址會自動去重。代幣地址留空就是查原生幣。

<figure><img src="../.gitbook/assets/batch2-cb-list.png" alt=""><figcaption><p>貼上地址，確認有效數量；代幣地址可留空</p></figcaption></figure>

### 2. 點「查詢餘額」

一批地址走一次批次請求，結果會列出每個地址的原生幣或代幣餘額。

<figure><img src="../.gitbook/assets/batch2-cb-result.png" alt=""><figcaption><p>查詢結果：地址、餘額與總計</p></figcaption></figure>

### 3. 匯出或繼續操作

結果可以匯出成表格，也可以直接帶去批次轉賬繼續分發。

## 結果與注意事項

* 批次讀取地址的原生幣和代幣餘額，只讀不花錢。
* 結果可以匯出，方便核對空投名單。
* 地址格式不對會跳過或標紅。

## 常見問題

### Q: 批次查餘額支援哪些資產？

**A:** 支援查詢多條公鏈的代幣餘額。

### Q: 為什麼有的地址顯示餘額為 0？

**A:** 該地址確實無餘額，或代幣合約未正確填寫。

### Q: 需要消耗 Gas 或手續費嗎？

**A:** 餘額查詢是鏈上只讀操作，不消耗 Gas，不收費。

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/GTokenTool/GTokenTool-Docs)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
