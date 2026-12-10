---
description: Sui 鏈批次轉賬：一個錢包向多個地址分發 SUI 或代幣。
---

# Sui鏈批次轉賬教程

GTokenTool 的批次分發工具包含四種模式：**一轉多、多轉一、多對多、中轉轉賬**。本教程介紹最常用的「一轉多」：從一個錢包向多個地址批次傳送 SUI 或代幣。支援貼上地址或上傳 Excel / CSV / TXT 名單，可統一金額或按區間隨機。

平臺服務費為 **2 SUI / 筆**（以頁面顯示為準），網路 Gas 另付。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包內準備充足的 SUI：除轉賬金額外，還要覆蓋服務費與網路 Gas。
3. 準備收款地址清單（每行一個地址，可帶金額）。

## 操作步驟

### 1. 開啟批次轉賬頁面

批次轉賬：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

右上角確認網路為「主網」，點選「連線錢包」。頁面右側「本模組」可以在四種模式間切換，當前為「一轉多」。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 選擇要傳送的代幣

在「空投物件」中點選代幣，選擇要傳送的 SUI 或具體代幣；右側會顯示代幣型別、精度與錢包餘額。

<figure><img src="../.gitbook/assets/batch1-token.png" alt="選擇空投代幣"><figcaption><p>空投物件：選擇代幣並檢視餘額</p></figcaption></figure>

### 3. 填寫接收地址

在「接收地址」中按行填寫地址和金額（`地址,金額`），也可以：

* **上傳檔案**：匯入 Excel / CSV / TXT（表格含地址、金額兩列）；
* **直接貼上**：每行一個，或逗號/空格分隔；
* 只填地址時，可先用右側「統一金額」一次性補齊。

<figure><img src="../.gitbook/assets/batch1-address.png" alt="填寫接收地址"><figcaption><p>接收地址：上傳檔案或按行填寫地址與金額</p></figcaption></figure>

### 4. 設定金額

在「金額」區選擇「統一金額」或「區間隨機」，輸入金額後點擊「應用到全部 N 個」：

* **統一金額**：所有地址使用同一數量；
* **區間隨機**：在最小/最大之間為每個地址隨機生成金額。

<figure><img src="../.gitbook/assets/batch1-amount.png" alt="設定金額"><figcaption><p>金額：統一金額或區間隨機，並應用到全部</p></figcaption></figure>

### 5. 傳送並在錢包確認

核對接收地址與金額（數量必須與左側地址逐行對應），點擊發送按鈕，在錢包中確認交易。

<figure><img src="../.gitbook/assets/batch1-send.png" alt="費用與傳送"><figcaption><p>費用區：核對總額、服務費後傳送</p></figcaption></figure>

## 結果與注意事項

* 頁面提示成功，且能在 Suiscan 查到對應交易，即表示該批已傳送。
* 服務費為 **2 SUI / 筆**（以頁面顯示為準），網路 Gas 另付。
* 地址與金額必須逐行對應，數量不一致會導致校驗失敗。
* 支援上傳 Excel / CSV / TXT 名單，也可直接貼上；提交前請在頁面核對地址。
* 地址較多時會按批處理，需在錢包中逐批確認。

## 常見問題

### Q: 可以給每個地址發不同金額嗎？

**A:** 可以。按「地址,金額」逐行填寫，或用「區間隨機」批次生成不同金額。

### Q: 支援哪些名單格式？

**A:** 支援直接貼上、Excel、CSV、TXT；表格需包含地址與金額兩列，頁面提供模板下載。

### Q: 其他三種模式在哪裡？

**A:** 頁面右側「本模組」可切換到「多轉一、多對多轉賬、中轉轉賬」。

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
