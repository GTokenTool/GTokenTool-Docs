---
description: 按自定義規則監控代幣買單，並通過 Telegram 提醒或自動執行凍結。
---

# Solana自動凍結教程

自動凍結會監控你選擇的 Solana 代幣，並按規則處理符合條件的持倉賬戶；也可以先通過 Telegram 傳送提醒，再由你確認。可以讓一個錢包監控整個代幣佇列，也可以讓錢包與代幣按順序對應。啟動後請保持當前頁面開啟。

## 準備事項

1. 一臺電腦或一部手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 要監控的代幣地址。
3. 用於執行凍結的錢包，需要在「凍結執行錢包」中匯入。請不要把私鑰發給任何人，也不要在聊天或截圖裡暴露私鑰。
4. 跟蹤錢包內準備足夠的 SOL 和代幣，以及少量 USDC。頁面「說明」寫明：目前支援新增和跟蹤 Raydium CLMM 的 USDC 流動性池。
5. 如需接收 Telegram 提醒，請先按 [設定自動凍結播報教程](set-up-auto-freeze-broadcasts-tutorial.md) 準備好群 ID。本頁的「Telegram 通知」預設關閉，需要手動開啟。
6. 頁面顯示費用 5%；Solana 網路費與優先費另行收取。

## 操作步驟

### 1. 進入自動凍結頁面並連線錢包

開啟自動凍結頁面：[https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

點選右上角的 **Connect** 連線錢包，並確認網路為 **Solana Mainnet**。

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="自動凍結頁面，右上角為 Connect 和 Solana Mainnet"><figcaption><p>進入自動凍結頁面，連線錢包並確認網路為 Solana Mainnet</p></figcaption></figure>

### 2. 選擇監控模式

在「監控設定」中選擇模式。頁面預設選中「一對多監控」，並說明：只需選擇一個錢包，即可監控所有已選代幣。「多對多監控」則是錢包與代幣對應，第 1 個錢包對應第 1 個代幣，依此類推。所有代幣共用一個簽名錢包時選擇「一對多」；每個代幣需要獨立錢包時選擇「多對多」。

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="監控設定：一對多監控、自動凍結、自動掛上監控、進階設定"><figcaption><p>預設「一對多監控」。自動凍結和自動掛上監控預設關閉</p></figcaption></figure>

### 3. 按需開啟「自動凍結」和「自動掛上監控」

「自動凍結」預設關閉，說明為：預設通過 TG 機器人半自動凍結。

「自動掛上監控」預設關閉，說明為：需要配合自動化做市使用，開啟即可自動同步代幣資訊並掛上監控，無需手動執行，使用前建議先清空代幣列表。如果你沒有在使用配套的自動化做市，請保持關閉。

自動凍結和 Telegram 提醒是兩個獨立開關，可以只開其中一項，也可以同時開啟。

### 4. 按需展開「進階設定」（選填）

「進階設定」標記為選填，預設收起。開啟後可以設定通知、觸發條件和白名單。

**Telegram 通知：** 本頁預設關閉。開啟後會出現「群 ID」，佔位提示為「輸入你的電報群 ID」。獲取群 ID 和邀請播報機器人的方法，見 [設定自動凍結播報教程](set-up-auto-freeze-broadcasts-tutorial.md)。

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="開啟後的 Telegram 通知和群 ID"><figcaption><p>本頁 Telegram 通知預設關閉，開啟後填寫「群 ID」</p></figcaption></figure>

**觸發條件：** 預設全部觸發。「按買單大小過濾」預設關閉。開啟後會出現「SOL 買入數量 ≥」和「TOKEN 買入數量 ≥」，佔位提示為「不設定這個條件就留空」。這裡沒有 USDC 欄位。

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="按買單大小過濾：SOL 買入數量和 TOKEN 買入數量"><figcaption><p>開啟「按買單大小過濾」後，按 SOL 買入數量或 TOKEN 買入數量設定條件</p></figcaption></figure>

**凍結白名單：** 已新增白名單地址不會被凍結。開啟後按「每行一個錢包地址」填寫。

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="凍結白名單，佔位為每行一個錢包地址"><figcaption><p>凍結白名單：每行一個錢包地址</p></figcaption></figure>

**DEX 選擇 / 流動性池路由：** 預設值為 PumpFun Swap，下拉選專案前為 Raydium CLMM 和 PumpFun Swap。與此同時，頁面「說明」寫的是：「目前支援新增和跟蹤 Raydium CLMM 的 USDC 流動性池，請確保跟蹤錢包有足夠的 SOL 和代幣，少量的 USDC。」以及「若要補充代幣，請先關閉跟蹤。如果關閉失敗，請重新整理網頁。」下拉中有 PumpFun Swap，說明裡目前只寫了 Raydium CLMM。請以你實際要監控的池子為準，在頁面上選擇對應的 DEX，並留意「說明」中的提示。

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="DEX 選擇下拉：Raydium CLMM 和 PumpFun Swap"><figcaption><p>DEX 選擇目前為 Raydium CLMM 和 PumpFun Swap，預設 PumpFun Swap</p></figcaption></figure>

### 5. 在代幣佇列中新增代幣

「代幣佇列」提供「新增代幣」「刪除選中」「執行選中」「停止選中」。表格列包括：代幣地址、捕捉買單、狀態。佇列為空時會提示：佇列中還沒有代幣，請先新增或批次匯入；請輸入代幣地址，一行一個。

點選「新增代幣」或「+ 新增代幣」後，彈出的「新增代幣監控」視窗與跟賣頁面相同：請輸入代幣地址，一行一個，底部顯示去重後的地址數量，可「清空」或「確定」。

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="新增代幣監控視窗"><figcaption><p>在代幣佇列中新增代幣，一行一個地址</p></figcaption></figure>

若要補充代幣，請先關閉跟蹤。如果關閉失敗，請重新整理網頁。

### 6. 匯入凍結執行錢包

在「凍結執行錢包」中點選「匯入錢包」。還可以使用「重新整理錢包」「全部刪除」，以及「轉賬」「歸集」。表格列包括：#、地址、SOL 餘額、基礎代幣、操作。空狀態會提示：還沒有匯入錢包，點「匯入錢包」新增。頁面說明：「請根據需求匯入，可以匯入重複的錢包。」

一對多模式下，所有已選代幣共用一個簽名錢包。多對多模式下，第 1 個錢包對應第 1 個代幣，錢包勾選數不能超過已選代幣數；取消代幣後，超出上限的錢包會自動取消勾選。

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="凍結執行錢包空狀態"><figcaption><p>匯入凍結執行錢包。未匯入時列表為空</p></figcaption></figure>

### 7. 點選「執行選中」，保持頁面開啟

先勾選要監控的代幣和對應錢包，核對監控規則後，點選「執行選中」。需要停止時，點選「停止選中」。執行期間請保持當前頁面開啟。

執行日誌在沒有事件時會提示啟動後可檢視捕捉到的買單和結果。可以用「清空日誌」清除記錄。日誌下方標有「費用: 5%」。

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="代幣佇列與執行日誌，費用 5%"><figcaption><p>在代幣佇列中點選「執行選中」，並在執行日誌中檢視結果。底部顯示費用 5%</p></figcaption></figure>

如果已經開啟 Telegram 通知，群裡也會收到提醒。下圖僅用於對照訊息格式，不是本次操作的結果。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram 自動凍結提醒示例"><figcaption><p>電報提醒格式示例（非本次操作結果）</p></figcaption></figure>

## 結果與注意事項

* 執行期間必須保持當前頁面開啟，否則監控可能中斷。
* 自動凍結和 Telegram 提醒相互獨立，可以按需要只開一項，或同時開啟。
* 頁面顯示費用 5%；Solana 網路費與優先費另行收取。
* 「DEX 選擇」目前包含 PumpFun Swap 和 Raydium CLMM，但「說明」目前只寫了 Raydium CLMM 的 USDC 流動性池。請同時閱讀這兩處，按你要監控的池子選擇，不要忽略「說明」中的資金準備提示。
* 若要補充代幣，請先關閉跟蹤；關閉失敗時重新整理網頁。

## 常見問題

### Q: 自動凍結是怎麼收費的？

**A:** 頁面顯示 5% 服務費。Solana 網路費與優先費另行收取。

### Q: 自動凍結支援哪些池子？

**A:** 「DEX 選擇 / 流動性池路由」的下拉選專案前為 Raydium CLMM 和 PumpFun Swap，預設值為 PumpFun Swap。頁面「說明」另寫明：目前支援新增和跟蹤 Raydium CLMM 的 USDC 流動性池。這兩處請一併檢視。

### Q: 怎麼設定 Telegram 提醒？

**A:** 見 [設定自動凍結播報教程](set-up-auto-freeze-broadcasts-tutorial.md)。在本頁開啟「進階設定」，開啟「Telegram 通知」，填寫群 ID。自動凍結和 Telegram 提醒是兩個獨立開關。

### Q: 一對多和多對多有什麼區別？

**A:** 一對多模式下，一個簽名錢包監控全部所選代幣；多對多模式下，第 1 個錢包對應第 1 個代幣，錢包勾選數不能超過已選代幣數。

### Q: 多對多模式可以勾選比代幣更多的錢包嗎？

**A:** 不可以。錢包勾選會跟隨已選代幣數變化；取消代幣後，超出上限的錢包會自動取消勾選。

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
