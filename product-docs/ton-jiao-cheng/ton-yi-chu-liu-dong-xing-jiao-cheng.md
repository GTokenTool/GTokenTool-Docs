---
description: 從 STON.fi 池子撤出流動性，按 LP 份額贖回兩種資產。
---

# TON移除流動性教程

移除流動性工具用於從 STON.fi 池子撤出流動性：選擇錢包裡持有的 LP 倉位，設定撤出比例，確認後池子會按你的 LP 份額退回基礎代幣和報價代幣。支援單個錢包操作，也支援匯入多個錢包批次撤池。

平臺服務費為 **2 TON/錢包操作**，鏈上 Gas 另付。

## 準備事項

1. 持有 LP 的錢包，或準備匯入的私鑰/助記詞。
2. 確認要撤出的池子和 LP 數量；LP 可以在代幣列表或 STON.fi 檢視。
3. 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付。
4. 撤池會按鏈上執行時的池子狀態退回兩種資產，實際數量可能與預覽略有差異。

## 操作步驟

### 1. 開啟移除流動性頁

開啟頁面：[https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

頁面頂部可以選擇操作模式：

* **錢包操作**：使用已連線的錢包，一個錢包每一步籤一次名；
* **私鑰操作**：匯入私鑰或助記詞，在本地簽名，適合多個錢包批次撤池。

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="移除流動性"><figcaption><p>移除流動性頁面</p></figcaption></figure>

### 2. 找到 LP 倉位並選擇

連線錢包或匯入錢包後，點「重新整理」，頁面會在「我的流動性」裡列出地址持有的池子、LP 餘額、LP 佔比和估值。核對池子後點「選擇」。

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="LP 倉位"><figcaption><p>紅框：選擇要撤出的 LP 倉位</p></figcaption></figure>

### 3. 設定撤出比例

可以選擇 **25%、50%、75%、100%**，也可以輸入自定義 LP 數量。頁面會顯示預計退回的基礎代幣和報價代幣數量。

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="撤出比例"><figcaption><p>紅框：選擇 100% 或輸入自定義比例</p></figcaption></figure>

### 4. 簽名並核對

點選「從 N 個錢包撤池」，在錢包裡確認交易。完成後檢查錢包裡的兩種代幣餘額，併到 TON 區塊瀏覽器核對交易結果。

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="撤池按鈕"><figcaption><p>紅框：核對後點「從 1 個錢包撤池」</p></figcaption></figure>

## 結果與注意事項

* 錢包確認後，LP 被銷燬，池子按當前儲備和你的 LP 份額退回兩種資產，即表示撤池完成。
* 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付；多個錢包分別簽名、分別計費。
* 實際退回數量由鏈上執行時的池子狀態決定，可能與預覽略有差異，包含無常損失因素。
* 撤池不可撤銷；簽名前核對池子、LP 數量和撤出比例。

## 常見問題

### Q: 撤池會把兩種代幣都退回嗎？

**A:** 會。銷燬 LP 後，池子按當前儲備和你的 LP 份額退回基礎代幣和報價代幣，實際數量以鏈上執行結果為準。

### Q: 撤池有額外價格風險嗎？

**A:** 有。池子比例會隨交易變化，撤出時按當時比例結算，可能包含無常損失；預覽只是估算。

### Q: 多個錢包怎麼撤池？

**A:** 切到「私鑰操作」，匯入多個錢包的私鑰或助記詞，選擇撤出比例後逐個簽名；每個錢包單獨計算服務費。

### Q: 撤池收多少服務費？

**A:** 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付，以錢包確認頁顯示的金額為準。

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
