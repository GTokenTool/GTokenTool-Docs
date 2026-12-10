---
description: 在市值管理頁面的 DEX 選擇中選用 Bonk。現網沒有單獨的 Letsbonk 介面。
hidden: true
---

# Letsbonk代幣使用Jup市值教程

如果你要交易的代幣在 Bonk 場所，仍使用同一個「市值管理」頁面。在「DEX 選擇」中選「Bonk」即可。現網下拉選單裡沒有 Letsbonk 或 LetsBonk 這個名稱，也沒有單獨的 Letsbonk 介面。

完整步驟（選擇代幣對、匯入錢包、四種模式、費用和執行日誌）見 [Jup市值管理機器人教程](jup-volume-bot.md)。本篇只說明如何選到 Bonk。

## 影片演示

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## 準備事項

1. 一臺電腦或一部手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 目標代幣地址，以及要執行交易的錢包。請確認該代幣的底池在 Bonk。
3. 費用與市值管理其他選項相同：每筆錢包交易收取 0.001 SOL 平臺服務費，會員價為 0.0001 SOL；另需支付網路費、Gas 優先費、交易場所費用與滑點。
4. 執行期間必須保持當前頁面開啟。

## 操作步驟

### 1. 進入市值管理頁面

開啟 [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)。左側導航為「市值」，預設 DEX 為 PumpFun AMM。也可以從 [Raydium 入口](raydium-volume-bot.md) 進入。點選右上角的 **Connect**，並確認網路為 **Solana Mainnet**。本文截圖均為未連線錢包時的空狀態。

<figure><img src="../../.gitbook/assets/jup-enter.png" alt="市值管理頁面，預設 DEX 為 PumpFun AMM"><figcaption><p>進入市值管理頁面。這不是單獨的 Letsbonk 介面</p></figcaption></figure>

### 2. 在「DEX 選擇」中選「Bonk」

在「代幣對」中開啟「DEX 選擇」。下拉選單共 11 項，其中有「Bonk」，沒有 Letsbonk 或 LetsBonk。完整列表為：Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、PUMP、PumpFun AMM、BoopFun、Moonit、Meteora、Orca、Believe。

選中「Bonk」後，再選擇目標代幣和基礎代幣，在「錢包列表」中點選「匯入錢包」，並設定拉盤、砸盤、刷交易量或防夾刷量。這些步驟與主教程相同，此處不再重複貼上。

<figure><img src="../../.gitbook/assets/d9-jup-dex.png" alt="DEX 選擇下拉選單中可見 Bonk"><figcaption><p>在 DEX 選擇中選「Bonk」。選單裡沒有 Letsbonk 這個名稱</p></figcaption></figure>

### 3. 按市值管理的常規步驟開始

核對引數後，在「執行日誌」中點選「開始」，並保持當前頁面開啟。拉盤示例見 [Jup市值管理機器人教程](jup-volume-bot.md)，防夾刷量見 [市值防夾刷量教程](pump.fun-market-cap-anti-pinch-brush-amount.md)，砸盤與多執行緒見 [市值多執行緒快速砸盤教程](market-cap-multi-threaded-rapid-market-dumping.md)。

## 結果與注意事項

* Bonk 只是同一頁「DEX 選擇」裡的一個選項，不是單獨的 Letsbonk 產品或另一套介面。
* 每筆錢包交易收取 0.001 SOL 平臺服務費，會員價為 0.0001 SOL；另需支付網路費、Gas 優先費、交易場所費用與滑點。
* 如果代幣有多個底池，請選擇相應的 DEX。選錯場所可能導致交易失敗或產生損失。
* 執行期間必須保持當前頁面開啟。每一筆都是真實的鏈上交易。

## 常見問題

### Q: 現網還有沒有叫 Letsbonk 的 DEX？

**A:** 「DEX 選擇」下拉選單裡的名稱是「Bonk」，沒有 Letsbonk 或 LetsBonk。請按選單標籤選擇。

### Q: 選了 Bonk 之後，模式和費用有變化嗎？

**A:** 沒有單獨的一套引數。四種模式、錢包列表、執行日誌和費用都與其他 DEX 選項相同，見 [Jup市值管理機器人教程](jup-volume-bot.md)。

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
