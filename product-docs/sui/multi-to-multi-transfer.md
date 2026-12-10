---
description: Sui 鏈多對多轉賬：傳送錢包與接收地址自由組合。
---

# Sui鏈多對多轉賬教程

GTokenTool 批次分發的「多對多轉賬」模式支援**多個傳送錢包與多個接收地址自由組合**，可統一金額、按接收地址自定義金額，或讓每個傳送錢包轉出全部可用餘額。適合一個專案方同時管理多批錢包與地址的批次分發。

平臺服務費以頁面顯示為準，網路 Gas 另付。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 傳送錢包的私鑰（每行一個，僅支援 Ed25519 Sui 私鑰）。
3. 接收地址清單（每行一個，自動去重）。
4. 各發送錢包預留少量 SUI 支付 Gas。

## 操作步驟

### 1. 開啟多對多頁面

多對多轉賬：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

右上角確認網路為「主網」，也可以從右側「本模組」切換過來。頁面按「準備 → 確定 → 批次傳送」三步進行。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 選擇代幣與金額模式

* **代幣**：選擇要傳送的 SUI 或具體代幣；
* **金額模式**：
  * **固定金額**：每個接收地址傳送相同數量；
  * **自定義金額**：為每個接收地址單獨設定金額；
  * **使用全部餘額**：傳送錢包可用餘額全部轉出。

### 3. 填寫傳送錢包與接收地址

* **傳送錢包（私鑰）**：每行貼上一個私鑰，或上傳檔案；僅支援 Ed25519 Sui 私鑰；
* **接收地址**：每行一個地址，或上傳檔案；地址會自動去重。

<figure><img src="../.gitbook/assets/batch-mm-top.png" alt="多對多設定"><figcaption><p>金額模式、傳送錢包與接收地址</p></figcaption></figure>

<figure><img src="../.gitbook/assets/batch-mm-bottom.png" alt="數量與傳送"><figcaption><p>每個接收地址數量、餘額查詢與收發對映</p></figcaption></figure>

### 4. 設定每個接收地址數量

在「每個接收地址數量」中填寫傳送錢包向每個接收地址傳送的數量（固定金額模式）。

### 5. 查詢餘額併發送

點選「查詢餘額」核對傳送錢包餘額與收發明細，確認後進入「確定 → 批次傳送」，在錢包中逐筆確認。

## 結果與注意事項

* 傳送完成後可在 Suiscan 逐筆核對；頁面會顯示收發對映與結果。
* 私鑰僅在本瀏覽器中用於本地簽名，不會上傳；開始前請匯出並備份。
* 傳送錢包餘額不足付 Gas 時，該錢包的交易可能失敗，可補齊後重試。
* 服務費與打包方式以頁面顯示為準，網路 Gas 另付。

## 常見問題

### Q: 傳送錢包和接收地址數量必須相同嗎？

**A:** 不需要。兩者可以自由組合，按金額模式與「每個接收地址數量」決定傳送關係。

### Q: 私鑰支援哪些格式？

**A:** 僅支援 Ed25519 Sui 私鑰（每行一個），可在錢包中匯出後貼上或上傳檔案。

### Q: 地址會重複嗎？

**A:** 接收地址會自動去重，填寫時無需手動處理。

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
