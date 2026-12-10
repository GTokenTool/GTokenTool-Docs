---
description: 通過多箇中轉錢包分批、隨機間隔發放啟動資金，切斷直接轉賬關聯。
---

# 隱匿轉賬

隱匿轉賬從一個有錢的地址給一批新錢包發啟動資金，但不是讓同一個地址直接轉給每個錢包：錢會經過若干中轉地址，金額和時間間隔隨機化，每個地址一筆獨立交易，降低“一筆轉賬就歸堆”的直觀關聯。

三步走：生成中轉錢包 → 打錢 → 看進度。

## 準備事項

1. 一個 EVM 錢包工具頁面：[https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56)。
2. 出錢錢包的私鑰，錢包裡準備足夠的 BNB 付轉出金額、服務費和每一跳 Gas。
3. 要接收啟動資金的地址。
4. 中轉數量：一般 1–5 個；金額大、想更穩可以多填，但每多一箇中轉就多一次 Gas 和等待。

## 操作步驟

### 1. 生成中轉錢包

在 STEP 01 裡填寫中轉數量，點「生成 1 箇中轉」或按數量生成。中轉錢包在本地生成，不用另外準備。

<figure><img src="../../.gitbook/assets/wallet-distribute-step1.png" alt=""><figcaption><p>STEP 01：填寫中轉數量並生成中轉錢包</p></figcaption></figure>

生成後頁面會顯示助記詞。確認已經離線儲存，勾選「助記詞我已經存好了」，再點下一步。

<figure><img src="../../.gitbook/assets/wallet-distribute-generated.png" alt=""><figcaption><p>中轉錢包生成後儲存助記詞</p></figcaption></figure>

### 2. 打錢

進入 STEP 02，填寫：

* **出錢錢包私鑰**：當前持有這筆錢的地址。
* **轉出金額**：從這個錢包轉出多少；點「全部轉出」會清空該錢包。
* **到賬地址**：最後接收資金的錢包或交易所存款地址。

頁面會顯示中轉 Gas、服務費、出錢錢包 Gas 和預計到賬。

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>STEP 02：填寫出錢錢包、金額和到賬地址</p></figcaption></figure>

### 3. 看進度

點「開始打錢」，按頁面提示逐筆確認。進入 STEP 03 可以檢視每一跳的進度和交易狀態。

## 結果與注意事項

* 每增加一箇中轉地址收 0.0001 BNB，每一跳的 Gas 另算；換到其它鏈收 0.0001 個主幣。
* 中轉越多越難被串起來，但越慢、越貴；一般 1–5 個夠用。
* 它只能降低“直接轉賬”的關聯，鏈上不存在絕對匿名；時間和金額習慣仍可能被分析。
* 中轉助記詞必須離線儲存；丟失後中斷可能無法繼續，資金可能滯留在中轉地址。

## 常見問題

### Q: 能保證完全無法追蹤嗎？

**A:** 不能。它降低的是最直觀的直接轉賬關聯，鏈上分析仍可能用其它特徵做聚類。

### Q: 中轉地址要幾層？

**A:** 預設一層就夠：資金先進中轉，再由中轉分散發出。層數越多越慢、越貴。

### Q: 收費怎麼算？

**A:** 每增加一箇中轉地址 0.0001 BNB，每一跳 Gas 另算；其它鏈按 0.0001 主幣。

### Q: 助記詞丟了怎麼辦？

**A:** 中斷後可能無法繼續，資金可能滯留在中轉地址。生成後立刻離線儲存，別隻留在瀏覽器裡。

## 連線 GTokenTool

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/GTokenTool/GTokenTool-Docs)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
