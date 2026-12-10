---
description: Sui 鏈中轉轉賬：多級新錢包中轉，隱藏鏈上資金路徑。
---

# Sui鏈中轉轉賬教程

GTokenTool 批次分發的「中轉轉賬」模式通過**多級新錢包中轉**，把 SUI 從來源錢包逐級轉到最終接收地址，避免最終地址與來源地址直接關聯。中轉僅支援 SUI，中轉次數可設為 1–500 跳。

服務費按中轉地址與跳數計算（頁面示例：每 100 箇中轉地址約 10 SUI），每跳還需預留網路 Gas；到賬金額會低於輸入金額，以頁面預估為準。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 來源錢包（已連線），或來源錢包私鑰。
3. 足夠的 SUI：金額 + 服務費 + 每跳 Gas。
4. 最終接收地址。

## 操作步驟

### 1. 開啟中轉轉賬頁面

中轉轉賬：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

右上角確認網路為「主網」，也可以從右側「本模組」切換過來。頁面按「生成 → 複核 → 中轉」三步進行。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 選擇來源與代幣

* **來源**：選擇「錢包」（連線錢包）或「私鑰」；
* **代幣**：中轉僅支援 SUI。

### 3. 填寫金額與中轉次數

* **金額**：進入第一個中轉錢包的數量；
* **中轉次數**：可選 10 / 50 / 100 / 200 / 500，或自定義（1–500）。次數越多，耗時與 Gas 越高。

### 4. 填寫最終接收地址並檢視預估

輸入最終接收地址（接收剩餘 SUI 的最終地址），頁面會顯示預估：

<figure><img src="../.gitbook/assets/batch-relay-settings.png" alt="中轉設定與預估"><figcaption><p>中轉設定：來源、金額、次數、接收地址與預估</p></figcaption></figure>

* **服務費**：按中轉地址與跳數計；
* **Gas 扣除**：按鏈上實際 Gas；
* **最高到賬金額**：每次中轉扣除實際 Gas 後的到賬金額。

### 5. 生成中轉地址並逐級中轉

點選「生成中轉地址」，瀏覽器會本地生成多級中轉錢包。開始轉賬前請匯出並妥善儲存中轉錢包私鑰；隨後按頁面提示逐級簽名完成中轉。

## 結果與注意事項

* 每跳中轉都會扣除實際 Gas，最終到賬金額低於輸入金額；次數越多、Gas 越高。
* 中轉錢包在本地生成，請務必在開始前匯出並儲存私鑰，否則無法找回。
* 服務費按中轉地址與跳數計算（頁面示例：每 100 箇中轉地址約 10 SUI），以頁面預估為準。
* 僅支援 SUI；來源錢包餘額不足時可能中途失敗。

## 常見問題

### Q: 中轉怎麼收費？

**A:** 按中轉地址與跳數計費（每 100 箇中轉地址約 10 SUI），每跳另需預留網路 Gas；最終到賬會低於輸入金額。

### Q: 中轉錢包的私鑰需要儲存嗎？

**A:** 需要。中轉錢包在瀏覽器本地生成，開始前請匯出並妥善儲存。

### Q: 中轉次數可以改嗎？

**A:** 可以，支援 1–500 跳；次數越多耗時與 Gas 越高。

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
