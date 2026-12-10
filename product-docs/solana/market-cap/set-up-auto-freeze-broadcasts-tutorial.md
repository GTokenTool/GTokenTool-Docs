---
description: 把自動凍結的提醒傳送到 Telegram 群。
---

# 設定自動凍結播報教程

自動凍結可以把監控到的情況發到你指定的 Telegram 群，便於確認後再處理，也可以配合自動凍結一起使用。要使用這個功能，需要先取得群 ID，把播報機器人拉進群，再回到自動凍結頁面開啟通知並填寫群 ID。

## 準備事項

1. 一個可用的 Telegram 賬號，以及一個用於接收提醒的群（建議先用測試群）。
2. 群 ID。可以用機器人獲取，方法見下方步驟。超級群的群 ID 通常以 `-100` 開頭。
3. 已經開啟自動凍結頁面，準備填寫「群 ID」。設定方法見 [Solana自動凍結教程](solana-auto-freeze-tutorial.md)。

## 操作步驟

### 1. 獲取 Telegram 群 ID

在群裡邀請 <mark style="color:purple;">@raw\_data\_bot</mark>，然後傳送 `/start`。它會返回群的完整資訊，其中包含群 ID。請把群 ID 記下來，後面要填到自動凍結頁面。

示例（數字是佔位，請換成你自己的群 ID）：

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` 就是要填寫的群 ID。如果是超級群，群 ID 一般以 `-100` 開頭。

### 2. 邀請自動凍結播報機器人

在同一個群裡邀請 <mark style="color:purple;">@OfflineTxBot</mark>。邀請完成後，還需要在自動凍結頁面開啟「Telegram 通知」並填寫群 ID，提醒才會生效。

### 3. 在自動凍結頁面開啟通知並填寫群 ID

開啟自動凍結頁面：[https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

在「監控設定」中開啟「進階設定」（選填，預設收起）。本頁的「Telegram 通知」預設是關閉的，需要手動開啟，然後在「群 ID」中填入上一步複製的群 ID，佔位提示為「輸入你的電報群 ID」。

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="開啟 Telegram 通知並填寫群 ID"><figcaption><p>自動凍結頁預設關閉 Telegram 通知，開啟後填寫「群 ID」</p></figcaption></figure>

自動凍結和 Telegram 提醒是兩個獨立開關：可以只發送提醒、只開啟自動凍結，或兩者同時開啟。填寫後請保持頁面開啟。下圖是舊的播報格式示例，僅供對照訊息結構，不是本次操作的結果。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram 自動凍結提醒示例"><figcaption><p>電報提醒格式示例（非本次操作結果）</p></figcaption></figure>

## 結果與注意事項

* 群 ID 填錯、沒有邀請 <mark style="color:purple;">@OfflineTxBot</mark>，或沒有開啟「Telegram 通知」，都可能導致收不到訊息。
* 自動凍結頁面的 Telegram 通知預設關閉，和跟賣頁面（預設開啟）不一樣，需要先開啟開關再填寫群 ID。
* 自動凍結執行期間請保持自動凍結頁面開啟，否則監控和提醒可能中斷。
* 請不要把真實的個人 ID 或群 ID 發到公開場合。

## 常見問題

### Q: 為什麼還是收不到提醒？

**A:** 請依次確認：已經邀請 <mark style="color:purple;">@OfflineTxBot</mark> 進群；自動凍結頁面已開啟「進階設定」，並打開了「Telegram 通知」、填寫了正確的群 ID；監控已經啟動，並且頁面仍保持開啟。

### Q: 不開啟自動凍結，只開 Telegram 通知可以嗎？

**A:** 可以。頁面說明自動凍結和 Telegram 提醒是兩個獨立開關，可以只發送提醒，也可以兩者同時開啟。

### Q: 自動凍結頁面在哪裡填寫群 ID？

**A:** 在 [Solana自動凍結教程](solana-auto-freeze-tutorial.md) 對應的頁面中，開啟「進階設定」，使用「Telegram 通知」和「群 ID」。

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
