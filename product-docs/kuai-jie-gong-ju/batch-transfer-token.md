---
description: 可同時從一個地址向多個接收者傳送代幣。支援匯入 CSV 檔案，並可自定義等額或可變分配。在單筆交易中完成多次轉賬，節省高達 90% 的 Gas 費用。
---

# 批次轉賬 / 空投

批次轉賬工具專為需要高頻、大批次處理代幣分發的開發者及專案方設計。通過簡潔的互動介面，使用者可在一分鐘內完成從地址匯入到轉賬確認的全流程。

## 影片教學

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## 準備事項

* 連線錢包並確認網路，錢包裡準備原生幣付 Gas 和服務費。
* 準備要發的資產：留空代幣地址發原生幣，或填 ERC-20 / BEP-20 代幣地址。
* 整理地址和金額：CSV / TXT 檔案，或直接貼上「地址,金額」，一行一條。
* 服務費 0.01 原生幣 / 200 個地址一批，按批收。

## 操作步驟

### 1. 連線錢包

開啟 [批次空投](https://gtokentool.com/sendertoken?chainId=56)，連線錢包並確認網路。

<figure><img src="../.gitbook/assets/batch2-send-connect.png" alt=""><figcaption><p>連線錢包並確認網路</p></figcaption></figure>

### 2. 填寫空投物件和名單

代幣地址留空就是空投原生幣；填 ERC-20 地址會先按總額授權一次。地址和金額可以上傳 CSV/TXT，也可以直接貼上，一行一條。

<figure><img src="../.gitbook/assets/batch2-send-list.png" alt=""><figcaption><p>填好地址與金額，右側會顯示有效條數</p></figcaption></figure>

### 3. 核對服務費併發送

超過 200 個地址會自動分批，服務費按批收取；核對金額後點傳送，在錢包裡逐批確認。

<figure><img src="../.gitbook/assets/batch2-send-submit.png" alt=""><figcaption><p>核對服務費後傳送</p></figcaption></figure>

## 結果與注意事項

* 每批最多 200 個地址，超過會自動拆批，每批點一次確認。
* ERC-20 只在第 1 批授權一次，之後幾批複用；原生幣不需要授權。
* 服務費按批收，與地址數量無關；Gas 另付。
* 傳送前會先校驗地址和金額，格式不對會在付款前標出來。

## 常見問題

### Q: 批次轉賬是什麼？

**A:** 一次給多個地址同時傳送代幣，高效省 Gas。

### Q: 手續費怎麼算？

**A:** 每200個地址需要0.01 BNB，比單筆轉賬便宜。

### Q: 可以轉 BNB 嗎？

**A:** 支援代幣和 BNB 批次轉賬。

### Q: 傳送失敗會退回嗎？

**A:** 失敗金額自動退回，已成功部分不撤回。

GTokenTool 是一款高效、安全的 Solana 鏈上自動化工具，旨在幫助使用者無需程式碼即可快速實現 SOL 及 SPL 代幣的大規模空投和多地址分發。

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

