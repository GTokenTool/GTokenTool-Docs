# Tron批次傳送代幣教程

GTokenTool 的批次傳送工具用於從**一個錢包**向多個地址傳送 TRX 或 TRC-20 代幣：貼上或上傳地址與金額，核對後一次簽名按批發送。適合空投、獎勵分發和多地址轉賬。

平臺服務費為 **30 TRX / 批**，每批最多 **200** 個地址，不按地址收費；網路能量另算。TRX 和任意 TRC-20 代幣走同一套流程。

## 影片教程

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## 準備事項

1. TronLink，或任意會注入波場物件的瀏覽器錢包。
2. 要傳送的 TRX 或 TRC-20 代幣，以及收款名單；名單隻需兩列：地址、金額。
3. 錢包裡留夠 TRX：每批 30 TRX 服務費，再加網路能量；名單超過 200 個地址會拆成多批。
4. 網路選擇「正式網」。批次傳送的合約只部署在主網，測試網上該功能關閉。

## 操作步驟

### 1. 開啟批次傳送並連線錢包

開啟頁面：[https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

點右上角「連線錢包」並授權 TronLink，網路保持在「正式網」。

<figure><img src="../.gitbook/assets/tron-batch-connect.png" alt="連線錢包"><figcaption><p>右上角確認網路並連線錢包</p></figcaption></figure>

### 2. 選擇要空投的資產

* **代幣地址留空**：傳送 TRX 原生幣。
* **填入 TRC-20 合約地址**：傳送該代幣。第一次傳送時，需要先授權本批總額給批次合約，之後一次呼叫把你的額度逐筆轉出去，不需要每個地址籤一次。

<figure><img src="../.gitbook/assets/tron-batch-asset.png" alt="選擇空投資產"><figcaption><p>留空發 TRX，填合約地址發 TRC-20</p></figcaption></figure>

### 3. 準備接收名單

支援兩種方式：

* 直接在輸入框裡貼上，一行一個地址。
* 上傳 CSV、TXT 或 XLSX 檔案。表格只需兩列：地址、金額；老版 `.xls` 不支援，請另存為 `.xlsx` 或 CSV。

頁面提供名單模板下載。計算總額前，重複地址會自動合併成一筆，並在頁面上列出來。

<figure><img src="../.gitbook/assets/tron-batch-address.png" alt="準備接收名單"><figcaption><p>貼上名單或上傳 CSV / TXT / XLSX</p></figcaption></figure>

### 4. 設定金額

名單填好後設置金額，兩種方式：

* **統一金額**：所有地址同一個數額，輸入後點「應用到全部」。
* **區間隨機**：給出最小值和最大值，按行隨機分配，最多保留 6 位小數。

金額必須符合代幣的小數位。

<figure><img src="../.gitbook/assets/tron-batch-amount.png" alt="設定金額"><figcaption><p>統一金額或區間隨機</p></figcaption></figure>

### 5. 核對預覽與費用

「配對預覽」會把每一行地址和金額對應列出來，傳送前逐行核對。

費用分兩部分：

* **服務費**：每批最多 200 個地址，固定 30 TRX。
* **網路能量**：按鏈上 dry-run 逐行估算，無資料時按 32,000 能量兜底，再加 10% 餘量。

名單超過 200 個地址會自動切成連續批次，每批各收 30 TRX。

<figure><img src="../.gitbook/assets/tron-batch-fee.png" alt="核對預覽與費用"><figcaption><p>核對配對預覽和費用後點「開始空投」</p></figcaption></figure>

### 6. 簽名傳送

一份名單隻需要確認一次簽名。點「開始空投」，在 TronLink 彈窗裡確認；頁面右下角會顯示傳送進度和交易狀態，完成後可逐行核對結果。

{% hint style="info" %}
傳送 TRC-20 時，只把本批總額授權給批次合約，不會動用錢包裡的其他額度。
{% endhint %}

## 結果與注意事項

* 頁面提示成功，並能在 [TronScan](https://tronscan.org) 用交易雜湊或收款地址核對，即表示該批已上鍊。
* 每批最多 200 個地址；名單更長會拆成多批，每批各收 30 TRX。
* 重複地址會在計算總額前自動合併，避免同一個人被重複打款。
* 批次傳送只支援主網，測試網不開放這個功能。
* 網路能量按 dry-run 估算；實際消耗以鏈上為準。

## 常見問題

### Q: 批次傳送按地址收費嗎？

**A:** 不按地址。一批最多 200 個地址收 30 TRX，另外支付這批交易的網路能量；再發一批則再收 30 TRX。

### Q: 名單裡的重複地址會怎麼處理？

**A:** 計算總額前會合併成一筆，並把合併結果列在頁面上。

### Q: 一次最多能發多少個地址？

**A:** 單批 200 個。名單更長會自動切成連續批次，每批各自計 30 TRX。

### Q: 為什麼測試網不能批次傳送？

**A:** 批次合約只部署並配置在主網，測試網上這個功能是關閉的。

### Q: 需要把私鑰交給平臺嗎？

**A:** 不需要。連線錢包後由你自己的錢包簽名，平臺不會儲存私鑰。

## 連線 GTokenTool

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
