---
description: 從 Raydium 入口進入同一套市值管理工具，預設 DEX 為 Raydium AMM。
---

# Raydium市值管理機器人教程

Raydium 入口開啟的是同一套「市值管理」工具，只是左側導航為 Raydium，右側欄為「本模組 · Raydium 專區」，預設 DEX 為 Raydium AMM。頁面標題仍是「市值管理」，四種模式、錢包列表和執行日誌與 Jup 入口相同。完整的代幣對、模式和費用說明，見 [市值管理機器人教程](jup-volume-bot.md)。



## 影片演示

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## 準備事項

1. 一臺電腦或一部手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 目標代幣地址，以及要執行交易的錢包。
3. 匯入的錢包需要自備 SOL，用於支付平臺服務費、網路費和 Gas 優先費；買入時還要有足夠的基礎代幣。
4. 費用與 Jup 入口相同：每筆錢包交易收取 0.001 SOL 平臺服務費，會員價為 0.0001 SOL；另需支付網路費、Gas 優先費、交易場所費用與滑點。
5. 執行期間必須保持當前頁面開啟。

## 操作步驟

### 1. 從 Raydium 入口進入市值管理

開啟 Raydium 入口：[https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

確認左側導航為 Raydium，右側欄為「本模組 · Raydium 專區」，「DEX 選擇」預設為 Raydium AMM。點選右上角的 **Connect**，並確認網路為 **Solana Mainnet**、語言為中文。本文截圖均為未連線錢包時的空狀態。

<figure><img src="../../.gitbook/assets/raydium-enter.png" alt="從 Raydium 入口進入市值管理，預設 DEX 為 Raydium AMM"><figcaption><p>Raydium 入口的頁面標題仍是市值管理，預設 DEX 為 Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/e2-raydium-token.png" alt="代幣對，DEX 選擇預設為 Raydium AMM"><figcaption><p>與 Jup 入口相同的代幣對區域，只是預設 DEX 為 Raydium AMM</p></figcaption></figure>

頁面上沒有 RaydiumV2、RaydiumV3 或單獨的「池子型別」控制元件。如需在 Raydium 家族裡換池，請在「DEX 選擇」中改選 Raydium AMM、Raydium CPMM 或 Raydium CLMM。完整的 11 項列表，以及頁內說明裡「Raydium Auto」與下拉選單不一致的情況，見 [市值管理機器人教程](jup-volume-bot.md)。

### 2. 選擇代幣對、匯入錢包並設定模式

與主教程相同：在「代幣對」中選擇目標代幣和基礎代幣，在「錢包列表」中點選「匯入錢包」，再選擇拉盤、砸盤、刷交易量或防夾刷量。「使用必看」提示同樣適用：滑點不宜過高，買入不宜過快；如果有多個底池，請選擇相應的 DEX。

### 3. 點選「開始」，保持頁面開啟

「執行日誌」中的按鈕同樣是「開始」「停止」「清空日誌」「查流動性池」，右側顯示「費用: 0.001 SOL」。點選「開始」後請保持當前頁面開啟，需要結束時點選「停止」。本文沒有執行結果截圖，也沒有點選「查流動性池」或「全部賣出」。

<figure><img src="../../.gitbook/assets/e9-raydium-logs.png" alt="執行日誌：開始、停止、費用 0.001 SOL"><figcaption><p>Raydium 入口的執行日誌與 Jup 入口相同，費用為 0.001 SOL</p></figcaption></figure>

## 結果與注意事項

* 這是同一套「市值管理」工具的 Raydium 入口，不是另一套產品。預設 DEX 是 Raydium AMM，而不是 PumpFun AMM。
* 頁面上沒有 RaydiumV2、RaydiumV3 或單獨的「池子型別」控制元件。
* 每筆錢包交易收取 0.001 SOL 平臺服務費，會員價為 0.0001 SOL；另需支付網路費、Gas 優先費、交易場所費用與滑點。
* 執行期間必須保持當前頁面開啟。每一筆都是真實的鏈上交易。

## 常見問題

### Q: marketManagement 這個舊地址現在指向哪裡？

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` 會重定向到 Jup 入口 `https://sol.gtokentool.com/zh-CN/market/jupMarket`。若要從 Raydium 入口進入並預設選中 Raydium AMM，請使用 `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`。

### Q: 還可以選 Raydium V2 或 V3 嗎？

**A:** 現網頁面上沒有 RaydiumV2、RaydiumV3 或單獨的「池子型別」控制元件。請在「DEX 選擇」中直接選擇 Raydium AMM、Raydium CPMM 或 Raydium CLMM。

### Q: 費用和模式跟 Jup 教程一樣嗎？

**A:** 一樣。四種模式、錢包列表、執行日誌和費用都在同一個頁面上。完整步驟見 [Jup市值管理機器人教程](jup-volume-bot.md)。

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
