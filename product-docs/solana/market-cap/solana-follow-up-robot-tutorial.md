---
description: 監控指定代幣的買單，並按預設規則自動賣出。
---

# Solana跟賣機器人教程

跟賣機器人會監控你所選 Solana 代幣的買單，並按照賣出規則執行賣出。可以讓一個錢包監控全部已選代幣，也可以讓錢包與代幣按順序一一對應。啟動後請保持當前頁面開啟。

## 準備事項

1. 一臺電腦或一部手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 要監控的代幣地址。當前頁面的「賣出規則」中，流動性池路由為 RAYDIUM CLMM（當前支援），基礎代幣為 USDC。
3. 用於執行賣出的錢包。需要在「執行錢包」中匯入。頁面標明「本地會話 · 不託管私鑰」。請不要把私鑰發給任何人，也不要在聊天或截圖裡暴露私鑰。
4. 執行錢包內準備足夠的 SOL（用於支付網路費與優先費）、要賣出的代幣，以及少量 USDC。
5. 如需把賣出結果發到 Telegram，請先按 [設定跟賣播報教程](set-up-follow-up-selling-broadcasts-tutorial.md) 準備好群 ID。
6. 頁面顯示賣出手續費 5%。

## 操作步驟

### 1. 進入跟賣機器人頁面並連線錢包

開啟跟賣機器人頁面：[https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

點選右上角的 **Connect** 連線錢包，並確認網路為 **Solana Mainnet**。

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="跟賣機器人頁面，右上角為 Connect 和 Solana Mainnet"><figcaption><p>進入跟賣機器人頁面，連線錢包並確認網路為 Solana Mainnet</p></figcaption></figure>

### 2. 選擇監控模式並新增代幣

在「監控代幣」中選擇模式。頁面預設選中「多對多監控」：錢包與代幣對應，第 1 個錢包對應第 1 個代幣，依此類推。「一對多監控」則是：只需選擇一個錢包，即可監控所有已選代幣。

還沒有代幣時，列表會提示「還沒有代幣。新增一個代幣地址，建立第一個監控任務。」

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="監控代幣：一對多監控與多對多監控，列表為空"><figcaption><p>選擇「一對多監控」或「多對多監控」，然後新增代幣</p></figcaption></figure>

點選「+ 新增代幣」，在「新增代幣監控」視窗中按「請輸入代幣地址，一行一個」填寫。視窗底部會顯示去重後的地址數量。可以點選「清空」後重填，或點選「確定」新增。

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="新增代幣監控視窗"><figcaption><p>請輸入代幣地址，一行一個，確認後新增</p></figcaption></figure>

### 3. 設定賣出規則

「賣出規則」中，流動性池路由目前為 RAYDIUM CLMM，並標有「當前支援」；基礎代幣為 USDC。

「按買單大小過濾」和「清倉轉跟賣」可按需開啟。開啟「按買單大小過濾」後，可以填寫「USDC 金額至少」和「代幣數量至少」，留空表示不限制。開啟「清倉轉跟賣」後，可以填寫「USDC 閾值」：達到設定閾值時先整倉賣出一次，再繼續跟隨後續買單。不開啟過濾時，可以監控每筆捕捉到的買單。

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="賣出規則：RAYDIUM CLMM、基礎代幣 USDC"><figcaption><p>賣出規則：流動性池路由 RAYDIUM CLMM，基礎代幣 USDC</p></figcaption></figure>

### 4. 設定 Telegram 通知（可選）

「通知與基礎設施」是可選項，不填寫也能正常監控。跟賣頁面預設開啟「Telegram 通知」。在「群 ID」中填寫你的電報群 ID，佔位提示為「輸入你的電報群 ID」。獲取群 ID 和邀請播報機器人的方法，見 [設定跟賣播報教程](set-up-follow-up-selling-broadcasts-tutorial.md)。

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram 通知和群 ID"><figcaption><p>跟賣頁預設開啟 Telegram 通知，在「群 ID」中填寫群 ID</p></figcaption></figure>

### 5. 匯入執行錢包

在「執行錢包」中點選「匯入錢包」。還可以使用「重新整理錢包」「全部刪除」，以及「轉賬」「歸集」。表格列包括：#、地址、SOL 餘額、USDC 餘額、操作。空狀態會提示：還沒有匯入錢包，點「匯入錢包」新增。頁面說明：「請根據需求匯入，可以匯入重複的錢包。」

建議每次使用前點選「重新整理錢包」，以檢視最新余額。請不要在教程或聊天中貼上私鑰。

一對多模式下，一個錢包會監控全部已選代幣。多對多模式下，第 1 個錢包對應第 1 個代幣；頁面常見問題要求錢包勾選數必須與已選代幣數一致，使用說明中還寫明勾選數不能超過已選代幣數。

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="執行錢包空狀態"><figcaption><p>匯入執行錢包。未匯入時列表為空</p></figcaption></figure>

### 6. 核對啟動前檢查，點選「啟動未監控代幣」

在「啟動監控」中檢視「啟動前檢查」。未就緒時，會分別提示：代幣「至少選擇一個」，錢包對應「請匯入錢包」，賣出規則一側顯示「每筆捕捉到的買單」。檢查通過後，點選「啟動未監控代幣」。需要停止時，點選「停止選中」。

未完成代幣和錢包準備時，「啟動未監控代幣」不可用。

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="啟動前檢查、啟動未監控代幣、停止選中"><figcaption><p>核對啟動前檢查後，點選「啟動未監控代幣」</p></figcaption></figure>

### 7. 保持頁面開啟，檢視執行日誌

啟動後請保持當前頁面開啟。執行日誌在沒有事件時會顯示：「還沒有事件。啟動監控後，捕捉到的買單、賣出結果和交易連結會顯示在這裡。」可以用「清空日誌」清除記錄。日誌下方標有「賣出手續費 · 5%」和「本地會話 · 不託管私鑰」。

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="空的執行日誌，底部顯示賣出手續費 5%"><figcaption><p>執行日誌。底部顯示賣出手續費 5%，以及本地會話、不託管私鑰</p></figcaption></figure>

如果已經設定 Telegram 播報，群裡也會收到賣出相關訊息。下圖僅用於對照訊息格式，不是本次操作的結果。

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Telegram 賣出資訊示例"><figcaption><p>電報播報格式示例（非本次操作結果）</p></figcaption></figure>

## 結果與注意事項

* 每次賣出都是真實的鏈上交易。啟動前請核對監控模式、賣出規則、閾值和錢包對應關係。
* 執行期間必須保持當前頁面開啟，否則監控可能中斷。
* 賣出手續費為 5%。
* 一對多和多對多的錢包對應方式不同，匯入或勾選錢包前請先確認當前模式。

## 常見問題

### Q: 跟賣機器人是怎麼收費的？

**A:** 頁面顯示 5% 服務費（賣出手續費 5%）。

### Q: 跟賣機器人會使用哪些錢包？

**A:** 一對多模式下，一個錢包會監控全部所選代幣；多對多模式下，第 1 個錢包對應第 1 個代幣，並且錢包勾選數必須與已選代幣數一致。

### Q: 跟賣機器人會自動賣出嗎？

**A:** 會。當前賣出規則被觸發後，機器人會自動執行賣出。每次賣出都是真實的鏈上交易，因此啟動前請核對觸發條件、閾值和錢包對應關係。

### Q: 目前支援哪些池子？

**A:** 當前「賣出規則」中，流動性池路由為 RAYDIUM CLMM（當前支援），基礎代幣為 USDC。

### Q: 怎麼設定 Telegram 播報？

**A:** 見 [設定跟賣播報教程](set-up-follow-up-selling-broadcasts-tutorial.md)。在本頁開啟「Telegram 通知」，填寫群 ID 即可。

### Q: 平臺會保管我的私鑰嗎？

**A:** 頁面標明「本地會話 · 不託管私鑰」。請只在官方頁面的「匯入錢包」中操作，不要把私鑰發給任何人。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
