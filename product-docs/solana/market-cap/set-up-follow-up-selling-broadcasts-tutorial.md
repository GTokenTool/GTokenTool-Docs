---
description: 把跟賣機器人的執行結果傳送到 Telegram 群。
---

# 設定跟賣播報教程

跟賣機器人可以把捕捉到的買單和賣出結果發到你指定的 Telegram 群。要使用這個功能，需要先取得群 ID，把播報機器人拉進群，再回到跟賣頁面填寫群 ID。

## 準備事項

1. 一個可用的 Telegram 賬號，以及一個用於接收播報的群（建議先用測試群）。
2. 群 ID。可以用機器人獲取，方法見下方步驟。超級群的群 ID 通常以 `-100` 開頭。
3. 已經開啟跟賣機器人頁面，準備填寫「群 ID」。設定方法見 [Solana跟賣機器人教程](solana-follow-up-robot-tutorial.md)。

## 操作步驟

### 1. 獲取 Telegram 群 ID

在群裡邀請 <mark style="color:purple;">@raw\_data\_bot</mark>，然後傳送 `/start`。它會返回群的完整資訊，其中包含群 ID。請把群 ID 記下來，後面要填到跟賣頁面。

示例（數字是佔位，請換成你自己的群 ID）：

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` 就是要填寫的群 ID。如果是超級群，群 ID 一般以 `-100` 開頭。

### 2. 邀請跟賣播報機器人

在同一個群裡邀請 <mark style="color:purple;">@hdjfnmdbot</mark>。邀請完成後，還需要在跟賣頁面開啟通知並填寫群 ID，播報才會生效。

### 3. 在跟賣頁面填寫群 ID

開啟跟賣機器人頁面：[https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

在「賣出規則」下方找到「通知與基礎設施」。這是可選項，不填寫也能正常監控。跟賣頁面預設會開啟「Telegram 通知」。在「群 ID」中填入上一步複製的群 ID，佔位提示為「輸入你的電報群 ID」。

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="通知與基礎設施中的 Telegram 通知和群 ID"><figcaption><p>在「群 ID」中填寫你的電報群 ID</p></figcaption></figure>

填寫後，啟動監控並保持頁面開啟。若配置正確，群裡會收到賣出相關訊息。下圖是舊的播報格式示例，僅供對照訊息結構，不是本次操作的結果。

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Telegram 賣出資訊示例"><figcaption><p>電報播報格式示例（非本次操作結果）</p></figcaption></figure>

## 結果與注意事項

* 群 ID 填錯、沒有邀請 <mark style="color:purple;">@hdjfnmdbot</mark>，或沒有開啟「Telegram 通知」，都可能導致收不到訊息。
* 「通知與基礎設施」是可選項：不填寫群 ID 也可以正常監控，只是不會向 Telegram 發播報。
* 跟賣執行期間請保持跟賣頁面開啟，否則監控和播報可能中斷。
* 請不要把真實的個人 ID 或群 ID 發到公開場合。

## 常見問題

### Q: 為什麼還是收不到播報？

**A:** 請依次確認：已經邀請 <mark style="color:purple;">@hdjfnmdbot</mark> 進群；跟賣頁面已開啟「Telegram 通知」並填寫了正確的群 ID；跟賣監控已經啟動，並且頁面仍保持開啟。

### Q: 不填群 ID 可以跟賣嗎？

**A:** 可以。頁面說明「可選設定，不填寫也能正常監控」。群 ID 隻影響是否向 Telegram 傳送播報。

### Q: 跟賣頁面在哪裡填寫群 ID？

**A:** 在 [Solana跟賣機器人教程](solana-follow-up-robot-tutorial.md) 對應的頁面中，開啟「通知與基礎設施」，使用「Telegram 通知」和「群 ID」。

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
