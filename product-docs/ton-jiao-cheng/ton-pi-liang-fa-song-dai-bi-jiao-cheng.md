---
description: TON 批次轉賬完整步驟
---

# TON批次傳送代幣教程

用批次傳送工具，一次給多個地址發 TON 主幣或 Jetton 代幣。填寫代幣地址、貼上或上傳收款名單，核對預覽後逐批在錢包裡簽名即可。每批最多 100 個地址，平臺服務費 0.02 TON/地址，鏈上 Gas 另付。

## 影片教程

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## 準備事項

1. Tonkeeper 錢包（[Tonkeeper錢包安裝教程](https://docs.gtokentool.com/tw/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）。
2. 傳送 TON 時準備好轉賬金額和 Gas；傳送 Jetton 時按頁面提示預留 Gas，未用完的部分會自動退回。
3. 收款名單：地址和金額兩列，支援直接貼上、CSV、TXT、XLSX，也可以點「下載模板」。
4. 每批最多 100 個地址，平臺服務費 0.02 TON/地址。
5. 預設使用 TON 主網；測試網在網址後加 `?testnet`。

## 操作步驟

### 1. 連線錢包

開啟批次傳送頁面 [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send)，點選右上角「連線錢包」，選擇 Tonkeeper 並確認連線。

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>點選右上角「連線錢包」</p></figcaption></figure>

### 2. 選擇傳送物件

* 發 **TON 主幣**：代幣地址留空。
* 發 **其他代幣（Jetton）**：填入代幣的主合約地址，頁面會自動讀取名稱、簡稱和精度。

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>代幣地址留空即傳送 TON 主幣</p></figcaption></figure>

### 3. 填寫接收地址

支援三種方式，任選一種：

* **直接貼上：** 每行一個地址，也支援用逗號或空格分隔。
* **上傳名單：** 支援 CSV / TXT / XLSX，兩列「地址、金額」，可以點「下載模板」。
* **先貼地址後補金額：** 地址多的時候先只填地址，再用右側「統一金額」一次性補齊。

每批最多 100 個地址，超過會自動分批。

### 4. 填寫金額

地址和金額逐行對應，數量必須相同：

* **統一金額：** 整批發同一個數，填好後點「應用到全部」。
* **區間隨機：** 填最小值和最大值，隨機生成每個地址的金額。

兩欄頂部會顯示有效條數；格式不對的地址、沒有填金額的行會標紅，改完再繼續。

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>地址、金額逐行對應，下方預覽配對結果</p></figcaption></figure>

### 5. 核對預覽併發送

「配對預覽」會逐行列出地址、金額和狀態。簽名前核對：

* 有效地址數和總金額是否正確；
* 服務費是否和地址數對得上（0.02 TON/地址）。

確認後點擊「傳送」，在錢包裡逐批確認：

* 發 TON：每批一次確認，直接傳送。
* 發 Jetton：每批兩次確認，先授權批次合約使用本批額度，再發起分發。

批次合約會預留 Gas，未用完的部分會自動退回。

### 6. 費用說明

* **平臺服務費：** 0.02 TON/地址。
* **鏈上 Gas：** 以錢包確認頁顯示的金額為準。
* **示例：** 100 個地址 = 2 TON 服務費（不含 Gas），會自動分成一批發送。

## 結果與注意事項

* 每批在錢包確認後，頁面會按批次顯示結果；可以在 TON 區塊瀏覽器用交易雜湊或收款地址核對。
* 地址超過 100 個會自動分批，每批確認一次；傳送 Jetton 時每批需要授權和傳送兩次確認。
* 服務費按實際地址數計算，每個地址 0.02 TON；批次合約預留的 Gas 未用完會自動退回。
* 地址和金額必須逐行對應，數量不一致或格式不對的行會標紅，不要跳過修正直接傳送。

## 常見問題

### Q: 批次傳送 TON 和 Jetton 的流程一樣嗎？

**A:** 名單和預覽相同，但 Jetton 需要先授權批次合約使用本批額度，再發起分發，因此每批有兩筆確認；TON 直接傳送，只需一次確認。

### Q: 名單超過 100 個地址會怎樣？

**A:** 工具會自動拆成每批 100 個地址，並逐批請求籤名。服務費按實際地址數計算，每個地址 0.02 TON。

### Q: 為什麼錢包裡顯示的費用比服務費高？

**A:** 錢包確認金額還包含鏈上 Gas 和批次合約需要的預留餘額。平臺服務費只是其中一部分，未用完的 Gas 通常會自動退回。

### Q: 發 Jetton 為什麼要確認兩次？

**A:** 第一次是授權批次合約使用本批代幣額度，第二次才是把代幣按名單分發給各個地址。兩次都確認後才會完成傳送。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
