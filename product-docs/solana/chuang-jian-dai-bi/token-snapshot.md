---
description: 免費匯出 Solana 代幣的持幣地址和持倉資料，可按持倉排名或最低持倉量篩選，無需連線錢包。
icon: camera
---

# Solana 代幣快照教學

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana 代幣快照教學" — id: qVL4DOFyVAYAwo6cbyQD, path: /solana/chuang-jian-dai-bi/token-snapshot

***

### description: 免費匯出 Solana 代幣的持幣地址和持倉資料，可按持倉排名或最低持倉量篩選，無需連線錢包。

## Solana 代幣快照教學

GTokenTool 的代幣快照工具會讀取某個代幣在當前時間點的持倉分佈，按你設定的條件篩選持幣地址，並匯出為 xlsx 檔案。工具免費使用，不需要連線錢包。

快照常用於空投分發、確定投票權或獎勵名單，也可以用來檢視持幣集中度、識別大戶。

### 影片教程

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

### 準備事項

1. 要快照的代幣合約地址（Mint Address）。
2. 不需要連線錢包，也不收費。

### 操作步驟

#### 1. 開啟快照頁面並選擇主網

開啟 [代幣快照](https://sol.gtokentool.com/zh-TW/Token/Snapshot) 頁面，在網路節點中選擇 **Main**（主網）。此功能無需連線錢包。

<figure><img src="../../.gitbook/assets/tw-9jJLg5B3oj2tKZ25KooH-image.png" alt=""><figcaption><p>開啟代幣快照頁面並選擇主網</p></figcaption></figure>

#### 2. 輸入代幣地址

在“代幣地址”中貼上要快照的代幣地址。識別成功後，下方會顯示代幣的名稱和圖示，請確認是你要查詢的代幣。

<figure><img src="../../.gitbook/assets/zh-TW-Snapshot-02-form.png" alt=""><figcaption><p>輸入代幣地址並顯示代幣資訊</p></figcaption></figure>

#### 3. 設定篩選條件，點選“立即快照”

在“快照資料篩選”中設定要匯出的範圍：

* **持倉排名**：選擇 TOP100、TOP500、TOP1000、TOP2000 等檔位，或在“數量”中填寫要匯出的地址條數。
* **最低代幣持有量**：可選。填寫後，只保留持有量不低於該值的地址。

設定好後，點選“立即快照”。

#### 4. 檢視並下載快照結果

快照完成後，可以在頁面上檢視結果，並下載快照資料（xlsx 檔案，預設檔名為 wallets.xlsx），用於後續空投或分析。

<figure><img src="../../.gitbook/assets/tw-xtwyz9rtZzfqcOYkNUWm-image.png" alt=""><figcaption><p>下載快照資訊</p></figcaption></figure>

### 結果與注意事項

* 頁面提示下載成功、得到 xlsx 檔案，即表示快照完成。
* 快照資料基於生成時的區塊高度或時間點，之後持倉變動不會反映在已匯出的檔案中。如需最新資料，請重新快照。

### 常見問題

#### Q: 快照工具支援哪些型別的代幣？

**A:** 支援所有符合 SPL 標準的代幣，包括標準代幣、Token-2022 和持幣分紅代幣。

#### Q: 快照可以篩選哪些地址？

**A:** 可以篩選 Top 100–10000 的持幣地址，或設定最低持倉數量，自定義篩選目標使用者。

#### Q: 快照結果能匯出嗎？

**A:** 可以，匯出為 xlsx 檔案，方便空投分發或市場分析。

#### Q: 快照的資料準確嗎？

**A:** 快照資料基於某一個區塊高度或時間點，過了這個時間，持倉資料可能會發生變化。

#### Q: 代幣快照工具需要收費嗎？

**A:** 不收費，免費使用。

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**

\</cursor\_untrusted\_data\_1337>
