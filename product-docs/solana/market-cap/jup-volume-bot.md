---
description: 在市值管理頁面選擇代幣對和 DEX，匯入錢包後按拉盤、砸盤、刷交易量或防夾刷量執行批次交易。
---

# 市值管理機器人教程

市值管理可以預設並自動執行交易指令，在所選 DEX 上批次下單。文件裡的防夾刷量、多執行緒砸盤教程，以及 Raydium 入口，開啟的都是同一個「市值管理」頁面，只是預設 DEX 或講解的模式不同。

本篇從「市值」入口進入，開啟後預設 DEX 為 PumpFun AMM，並以「拉盤」作為完整示例。防夾刷量、砸盤與多執行緒、Raydium 入口的說明見文末連結。

## 影片演示

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## 準備事項

1. 一臺電腦或一部手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 目標代幣地址。基礎代幣（價值幣）開啟頁面時預設是 SOL。
3. 要執行交易的錢包。在「錢包列表」中點選「匯入錢包」新增。請不要把私鑰發給任何人，也不要在聊天或截圖裡暴露私鑰。
4. 匯入的錢包需要自備 SOL，用於支付平臺服務費、網路費和 Gas 優先費；買入時還要有足夠的基礎代幣。
5. 費用：市值管理每筆錢包交易收取 0.001 SOL 平臺服務費，會員價為 0.0001 SOL；每筆交易仍需支付 Solana 網路費、Gas 優先費、交易場所費用與滑點。連線錢包用於校驗會員身份和展示餘額，真正的交易由匯入的錢包簽名。
6. 執行期間必須保持當前頁面開啟。關掉標籤頁後，不會有伺服器繼續下單。

## 操作步驟

### 1. 進入市值管理頁面並確認網路

開啟市值管理頁面：[https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

左側導航為「市值」，右側欄為「本模組 · 市值管理」。頁面標題是「市值管理」，預設 DEX 為 PumpFun AMM。舊地址 `https://sol.gtokentool.com/zh-CN/market/marketManagement` 會重定向到本頁。

點選右上角的 **Connect** 連線錢包，並確認網路為 **Solana Mainnet**、語言為中文。本文截圖均為未連線錢包時的空狀態。

頁面上方有「市值管理」「執行歷史」兩個標籤，以及「全屏」。其下是「資料包表」（標註「當前資料每 40 秒自動重新整理」）和「校驗餘額」。

<figure><img src="../../.gitbook/assets/jup-enter.png" alt="市值管理頁面，左側為市值，預設 DEX 為 PumpFun AMM"><figcaption><p>從「市值」入口進入市值管理，連線錢包並確認網路為 Solana Mainnet</p></figcaption></figure>

### 2. 選擇代幣對和 DEX

在「代幣對」（01）中，點選「選擇目標代幣」填寫目標代幣。「基礎代幣（價值幣）」預設是 SOL（截圖中地址顯示為 So11...1112）。點選後會出現「選擇基礎代幣」視窗，列表為：SOL / Wrapped SOL、USDC / USD Coin、USDT / USDT、USD1 / USD1、ANTFUN / ANTFUN。

<figure><img src="../../.gitbook/assets/d2-jup-token.png" alt="代幣對：選擇目標代幣，基礎代幣為 SOL，DEX 為 PumpFun AMM"><figcaption><p>選擇目標代幣和基礎代幣。「市值」入口預設 DEX 為 PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d3-jup-base.png" alt="選擇基礎代幣視窗"><figcaption><p>選擇基礎代幣：SOL、USDC、USDT、USD1、ANTFUN</p></figcaption></figure>

「DEX 選擇」在「市值」入口預設是 PumpFun AMM。下拉選單共 11 項，選單標籤依次為：Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、PUMP、PumpFun AMM、BoopFun、Moonit、Meteora、Orca、Believe。選單裡沒有 Letsbonk 或 LetsBonk 這個名稱，也沒有名為 Raydium Auto、RaydiumV2、RaydiumV3 的選項，頁面上也沒有單獨的「池子型別」控制元件。

頁內說明提到，Raydium Auto 會在 AMM v4 / CPMM / CLMM 中自動選池；這是說明裡的說法，下拉選單裡並沒有「Raydium Auto」這一項。常見問題中寫明：一次跑多個代幣時，這些代幣必須使用同一種池子型別。

代幣對下方有「使用必看」提示：買入滑點不宜設定過高，買入時不宜過快，否則有被夾子機器人攻擊的風險；如果有多個底池，請選擇相應的 DEX。因設定或選池不當造成的經濟損失，平臺概不負責。請以頁面提示為準。

<figure><img src="../../.gitbook/assets/d9-jup-dex.png" alt="DEX 選擇下拉前半段"><figcaption><p>DEX 選擇前半段：Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、PUMP、PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d9b-jup-dex.png" alt="DEX 選擇下拉後半段"><figcaption><p>DEX 選擇後半段：PumpFun AMM、BoopFun、Moonit、Meteora、Orca、Believe</p></figcaption></figure>

### 3. 匯入錢包

在「錢包列表」（06）中，按鈕為「匯入錢包」「重新整理錢包」「全部刪除」「全部賣出」，以及「轉賬」「歸集」。表格列為：#、地址、SOL 餘額、操作、買入、賣出。空狀態提示：還沒有匯入錢包，點「匯入錢包」新增。底部顯示已匯入錢包和已勾選錢包數量。

「全部賣出」用於把所選錢包內的目標代幣賣出。本文只說明按鈕用途，沒有執行「全部賣出」。建議每次使用前點選「重新整理錢包」，檢視最新余額。請不要在教程或聊天中貼上私鑰。

<figure><img src="../../.gitbook/assets/d4-jup-wallets.png" alt="錢包列表空狀態"><figcaption><p>點選「匯入錢包」新增。未匯入時列表為空</p></figcaption></figure>

### 4. 先看四種模式，再以「拉盤」為例設定引數

「模式」（02）有四個選項：拉盤、砸盤、刷交易量、防夾刷量。Raydium 入口也是這四個模式。

* **拉盤：** 預設金額為「固定」0.01 SOL，也可以選「全部」「隨機」「隨機百分比」。執行間隔（秒）預設 0 到 1，滑點 (%) 預設 10，GAS 預設選中「預設」且數值為 500000（不是「快速」）。進階設定預設關閉：多執行緒、多幣同刷、最高買入限額、刷單輪數、即買即賣。沒有「目標價格」欄位。
* **砸盤：** 預設金額為「固定」1000（截圖中沒有 SOL 字尾）。執行間隔、滑點和 GAS 與拉盤相同。進階設定預設關閉：多執行緒、多幣同刷、刷單輪數。詳細步驟見 [市值多執行緒快速砸盤教程](market-cap-multi-threaded-rapid-market-dumping.md)。
* **刷交易量：** 買入機率 (%) 預設 50，賣出機率 (%) 預設 50，買入金額（SOL）預設 0.01 到 0.02，賣出金額百分比 (%) 預設 40 到 60，賣出代幣最小閾值（）預設 1。執行引數同上。進階設定預設關閉：多執行緒、多幣同刷、刷單輪數。
* **防夾刷量：** 金額選項與拉盤相同，預設也是「固定」0.01 SOL。進階設定預設關閉：多執行緒、多幣同刷、代幣作為手續費、閃電貸、刷單輪數。詳見 [市值防夾刷量教程](pump.fun-market-cap-anti-pinch-brush-amount.md)。

進階設定的說明是：「可選功能都收在這裡，預設摺疊；不需要就別動它。」

本篇以「拉盤」為例：確認模式為「拉盤」，核對金額、執行間隔、滑點和 GAS 後，再按需要開啟進階設定。

<figure><img src="../../.gitbook/assets/d5-jup-pump.png" alt="拉盤模式的預設金額、執行引數和進階設定"><figcaption><p>以「拉盤」為例：預設固定 0.01 SOL，執行間隔 0 到 1 秒，滑點 10%，GAS 預設 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d6-jup-dump.png" alt="砸盤模式預設引數"><figcaption><p>砸盤模式一覽。完整步驟見市值多執行緒快速砸盤教程</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d7-jup-volume.png" alt="刷交易量模式預設引數"><figcaption><p>刷交易量模式一覽：買入和賣出機率、買入金額區間、賣出金額百分比</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d8-jup-anti.png" alt="防夾刷量模式預設引數"><figcaption><p>防夾刷量模式一覽。完整步驟見市值防夾刷量教程</p></figcaption></figure>

### 5. 點選「開始」，檢視執行日誌

在「執行日誌」（07）中，按鈕為「開始」和「停止」。未選擇代幣時，「當前價格」可能顯示為 $ NaN。還可以使用「清空日誌」和「查流動性池」（本文只說明按鈕名稱，沒有點選「查流動性池」）。右側顯示「費用: 0.001 SOL」。

點選「開始」後請保持當前頁面開啟，需要結束時點選「停止」。執行結果會出現在日誌裡。本文沒有執行結果截圖。

<figure><img src="../../.gitbook/assets/d10-jup-logs.png" alt="執行日誌：開始、停止、費用 0.001 SOL"><figcaption><p>點選「開始」。費用為 0.001 SOL。未選擇代幣時，當前價格可能顯示為 $ NaN</p></figcaption></figure>

## 結果與注意事項

* 「市值」入口、Raydium 入口以及防夾刷量、砸盤教程，用的是同一個「市值管理」頁面。
* 每筆錢包交易收取 0.001 SOL 平臺服務費，會員價為 0.0001 SOL；另需支付網路費、Gas 優先費、交易場所費用與滑點。
* 買入滑點不要設得過高，買入也不要過快，否則有被夾子機器人攻擊的風險。如果代幣有多個底池，請選擇對應的 DEX。
* 執行期間必須保持當前頁面開啟。關掉標籤頁後，不會有伺服器繼續下單。
* 每一筆都是從你匯入的錢包發出的真實鏈上交易，會留下公開記錄。
* 當前頁面表單和幫助中沒有 Token2022、Ultra、GMGN、RPC 或智慧滑點相關文案，本文不再沿用舊教程裡的這些說法。

## 常見問題

### Q: 必須連線錢包嗎？只匯入私鑰可以嗎？

**A:** 連線錢包用於校驗會員身份和展示餘額；真正的交易由匯入的錢包簽名。匯入的錢包仍需自備 SOL 支付網路費與優先費，買入時還要有基礎代幣。請不要把私鑰發給任何人。

### Q: 跑一輪大概花多少錢？

**A:** 市值管理每筆錢包交易收取 0.001 SOL 平臺服務費，會員價為 0.0001 SOL，另加網路費、優先費、場所費用與滑點。請以頁面「費用: 0.001 SOL」和頁內「成本與提交」說明為準。

### Q: 下拉選單裡為什麼沒有 Raydium Auto？

**A:** 頁內說明提到 Raydium Auto 會在 AMM v4 / CPMM / CLMM 中自動選池，但「DEX 選擇」下拉選單裡沒有「Raydium Auto」這一項。請按選單標籤選擇，例如 Raydium AMM、Raydium CPMM 或 Raydium CLMM。

### Q: 重新整理或關閉頁面會怎樣？

**A:** 迴圈執行在當前頁面裡。離開頁面就會停止。引數與執行歷史可以留在本地，但關掉標籤頁後不會有伺服器繼續下單。整段任務期間請保持標籤頁開啟。

### Q: 這些交易會公開上鍊嗎？

**A:** 會。每一筆都是真實的鏈上交換，會產生真實費用並留下公開記錄。

### Q: 防夾刷量、砸盤、Bonk 和 Raydium 入口怎麼用？

**A:** 它們都在同一個「市值管理」頁面上。見 [市值防夾刷量教程](pump.fun-market-cap-anti-pinch-brush-amount.md)、[市值多執行緒快速砸盤教程](market-cap-multi-threaded-rapid-market-dumping.md)、[Raydium市值管理機器人教程](raydium-volume-bot.md)。Bonk 是「DEX 選擇」裡的一個選項，沒有單獨的 Bonk 頁面。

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
