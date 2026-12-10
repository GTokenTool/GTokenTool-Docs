---
description: 把代幣直接買進指定錢包地址，代幣不會先落到資金錢包裡。
---

# 定向買入教程

定向買入會把代幣直接買進你填寫的錢包地址，一行一個，代幣不會先落到資金錢包裡。可以用 SOL、USDC 或 USDT 支付，並自行選擇交易場所。每筆買入收取 0.001 SOL 服務費，寫在該筆買入交易裡。列表裡的地址各嘗試一次後自動停止。

## 準備事項

1. 一臺電腦或一部手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 要買入的代幣地址，以及接收代幣的錢包地址（每行一個）。
3. 一個資金錢包。本頁在「資金錢包」中用「私鑰」匯入，沒有名為「本地匯入」的按鈕。請不要把私鑰發給任何人，也不要在聊天或截圖裡暴露私鑰。本文不會展示已填寫的私鑰欄位。
4. 資金錢包內準備足夠的支付代幣（開啟頁面時預設是 SOL，也可以改用 USDC 或 USDT），以及足夠的 SOL，用於支付 0.001 SOL 服務費、網路費，以及收款地址還沒有代幣賬戶時建立賬戶所需的租金。
5. 舊地址 `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` 會重定向到現用入口。

## 操作步驟

### 1. 進入定向買入頁面並確認網路

開啟定向買入頁面：[https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

點選右上角的 **Connect** 連線錢包，並確認網路為 **Solana Mainnet**、語言為中文。本文截圖均為未連線錢包時的空狀態。

<figure><img src="../../.gitbook/assets/targetbuy-enter.png" alt="定向買入頁面，右上角為 Connect 和 Solana Mainnet"><figcaption><p>進入定向買入頁面，連線錢包並確認網路為 Solana Mainnet</p></figcaption></figure>

### 2. 填寫「買入代幣」，選擇支付代幣和 DEX

在「01 買入代幣」中，向「買入代幣」欄位填寫代幣地址，佔位提示為「請輸入代幣地址」。

支付代幣可選：SOL 原生代幣（開啟頁面時預設）、USDC 穩定幣、USDT 穩定幣。

「DEX 選擇」開啟頁面時預設是 Raydium CLMM。下拉選單共 10 項，選單標籤依次為：Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、Pump 官網、PumpFun Swap、BoopFun、Moonit、Meteora (Believe)、Orca。頁內說明裡可能寫成 Pump.fun、Boop.fun，步驟裡以選單標籤為準。選中某個 DEX 後，「當前交易路徑」會顯示從支付代幣到「目標代幣」，並帶上對應場所徽章。

頁內說明寫明：滑點固定為 10%（1000 bps）。本頁沒有可改的滑點輸入框。

<figure><img src="../../.gitbook/assets/c3-targetbuy-pay-dex.png" alt="支付代幣和 DEX 選擇，下拉前半段"><figcaption><p>支付代幣預設 SOL；DEX 選擇預設 Raydium CLMM。下拉前半段包括 Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、Pump 官網</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/c3b-targetbuy-pay-dex.png" alt="DEX 選擇下拉後半段"><figcaption><p>下拉後半段還包括 PumpFun Swap、BoopFun、Moonit、Meteora (Believe)、Orca</p></figcaption></figure>

### 3. 匯入資金錢包

在「02 資金錢包」中，欄位名是「私鑰」，空狀態會顯示徽章「尚未匯入」，輸入框佔位為「輸入 Base58 格式的私鑰」。右側的「讀取錢包」在尚未匯入時不可用。匯入成功後，可以檢視錢包地址、SOL 餘額和 TOKEN 餘額。

請只在官方頁面填寫私鑰，不要把私鑰發給任何人。本文截圖保持未匯入狀態，不會展示已填寫的私鑰。

全部費用由資金錢包支付：每筆買入的 0.001 SOL 服務費、網路費，以及收款地址還沒有代幣賬戶時的租金。

<figure><img src="../../.gitbook/assets/c4-targetbuy-wallet.png" alt="資金錢包：私鑰、尚未匯入、讀取錢包"><figcaption><p>資金錢包用「私鑰」匯入。未匯入時顯示「尚未匯入」，「讀取錢包」不可用</p></figcaption></figure>

### 4. 填寫要買入代幣的錢包地址

在「03 買入引數」中，向「要買入代幣的錢包地址」填寫收款地址，佔位提示為「每行一個錢包地址」。下方會顯示「每行一個錢包地址 · 去重後的地址數量」，空狀態為 0。

<figure><img src="../../.gitbook/assets/c5-targetbuy-receiver.png" alt="要買入代幣的錢包地址，空狀態"><figcaption><p>每行填寫一個收款地址，去重後的地址數量會顯示在下方</p></figcaption></figure>

### 5. 設定買入金額

預設情況下，「買入金額 · 隨機」是關閉的，單一欄位「買入金額」為 0.00001 SOL（固定值）。請按實際需要修改該金額，不要直接沿用頁面預設值，除非你就是要買這麼少。

<figure><img src="../../.gitbook/assets/c6-amount-default.png" alt="預設固定買入金額 0.00001 SOL"><figcaption><p>預設關閉「買入金額 · 隨機」，「買入金額」為 0.00001 SOL</p></figcaption></figure>

如果需要隨機金額，開啟「買入金額 · 隨機」，再填寫「最小」和「最大」。頁內說明寫明：隨機金額只抽一次，這一輪每個地址都用同一個數；想要精確數量就用固定金額。

<figure><img src="../../.gitbook/assets/c6-amount-random.png" alt="開啟買入金額 · 隨機後的最小和最大"><figcaption><p>開啟「買入金額 · 隨機」後，填寫最小和最大</p></figcaption></figure>

### 6. 點選「開始」，檢視執行日誌

在「04 執行引數」中，空閒時按鈕為「開始」，右側顯示「費用 0.001 SOL」。「執行日誌」的列為 #、時間、錢包地址、HASH。空狀態提示：「每次執行都會帶著錢包、時間和交易雜湊出現在這裡。」

點選「開始」後，地址會按順序逐個買入。走完最後一個地址後自動停止；頁內說明寫明中途也可以停止。某一行失敗會記在日誌裡，然後繼續下一個地址。請保持當前頁面開啟，直到任務結束。本文沒有執行結果截圖。

<figure><img src="../../.gitbook/assets/c7-targetbuy-logs.png" alt="執行引數：開始、費用 0.001 SOL、空的執行日誌"><figcaption><p>點選「開始」。費用為 0.001 SOL，執行日誌在空狀態時顯示說明文字</p></figcaption></figure>

## 結果與注意事項

* 代幣會直接買進你列出的收款地址，不會先轉到資金錢包再轉出。
* 每筆買入收取 0.001 SOL 服務費，寫在該筆買入交易裡；另外還有 Solana 網路費。收款地址還沒有代幣賬戶時，建立賬戶的租金也由資金錢包支付。
* 滑點固定為 10%（1000 bps），本頁不能改滑點。
* 請不要把資金錢包的私鑰發給任何人，也不要在截圖裡暴露私鑰。
* 任務進行期間請保持當前頁面開啟。每一筆都是真實的鏈上交易。

## 常見問題

### Q: 定向買入怎麼收費？

**A:** 每筆買入收取 0.001 SOL 服務費，寫在該筆買入交易裡。另外還有 Solana 網路費；收款地址還沒有代幣賬戶時，建立賬戶的租金由資金錢包支付。

### Q: 可以用哪些代幣支付？支援哪些 DEX？

**A:** 支付代幣是 SOL、USDC 或 USDT，開啟頁面時預設是 SOL。DEX 選擇的選單標籤是：Raydium AMM、Raydium CPMM、Raydium CLMM（預設）、Bonk、Pump 官網、PumpFun Swap、BoopFun、Moonit、Meteora (Believe) 和 Orca。滑點固定為 10%。

### Q: 頁面上有「本地匯入」按鈕嗎？

**A:** 沒有。資金錢包區域可見的是「私鑰」、徽章「尚未匯入」、佔位「輸入 Base58 格式的私鑰」，以及未匯入時不可用的「讀取錢包」。

### Q: 開啟隨機金額後，每個地址的金額都不一樣嗎？

**A:** 不是。區間在第一筆之前只抽一次，這一輪每個地址都用這個數。想要精確數量就用固定金額。

### Q: 其中一個地址失敗了會怎樣？

**A:** 這一行會在日誌裡標成失敗，然後繼續下一個地址。走完最後一個地址，或者你中途停止，整輪才結束。

### Q: 資金錢包的私鑰會上傳嗎？

**A:** 請只在官方頁面填寫。不要把私鑰發給任何人。本文不會展示已填寫的私鑰欄位。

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
