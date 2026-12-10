---
description: 在租金回收頁的「批次匯入錢包」模式中，批次關閉賬戶並取回租金；服務費 5%。
---

# Solana批次租金回收教程

批次租金回收與「當前錢包」租金回收是**同一工具**的不同頁籤。開啟批次入口會跳轉到：

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

（`/walletManagement/batchRentRecovery` 也會重定向到上述地址。）

在此模式可匯入多個錢包私鑰，一次掃描並關閉閒置賬戶。服務費仍為回收金額的 **5%**。頁面提示：每個地址需約 **0.00001 GAS**，餘額大於 **0.001 SOL** 才能回收；**推薦使用代付錢包**，由代付錢包支付 GAS。**USDC 不會被回收。**

## 影片教程

{% embed url="https://youtu.be/gRyFP1W362k" %}

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），用於連線與（可選）代付 Gas。
2. 待回收錢包的私鑰列表（每行一個），或可上傳的檔案。
3. 代付錢包或各待回收錢包留有足夠 SOL（推薦代付）。
4. 網路選擇 **Solana Mainnet**。演示截圖可能未真正連線，實際請選主網。

## 操作步驟

### 1. 開啟批次模式

開啟：[https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

確認已落在「批次匯入錢包」頁籤，標題仍為「關閉賬戶-回收 Solana」，副文案為批次關閉閒置賬戶、取回租金。

<figure><img src="../../.gitbook/assets/05-bulk-top.png" alt="批次租金回收表單"><figcaption><p>批次匯入錢包：服務費、匯入錢包與關閉所有賬戶</p></figcaption></figure>

也可從[租金回收](rent-withdrawal.md)頁切換頁籤進入。

### 2. 匯入錢包

點選「匯入錢包」，選擇「本地錢包助手」或「手動匯入錢包」。手動匯入時按行貼上私鑰或上傳檔案，系統去重；可勾選「同時儲存到本地錢包助手」。

<figure><img src="../../.gitbook/assets/05-batch-rent-recovery-import-modal.png" alt="批次匯入彈窗"><figcaption><p>匯入錢包彈窗（每行一個私鑰）</p></figcaption></figure>

{% hint style="warning" %}
私鑰僅在本地簽名。使用涉及私鑰的功能後，建議及時更換錢包；切勿因嫌麻煩忽視安全。
{% endhint %}

匯入後可檢視：錢包地址、所有賬戶、空賬戶、可領取 SOL、狀態、餘額等。可點「重新整理錢包」重新掃描。

### 3. 選擇關閉範圍

預設處理空賬戶。開啟「關閉所有賬戶」後，會關閉掃到的全部賬戶——**非空賬戶會先銷燬裡面的代幣**，而不只是空置賬戶。請確認無價值後再開啟。

### 4. 代付 Gas 與接收地址（推薦）

開啟「代付Gas（推薦）」，用餘額充足的錢包支付各地址所需 GAS。

「接收地址」可將回收的 SOL 打到指定地址；不填則回到對應賬戶。也可選「當前錢包」。

### 5. 確認回收

核對彙總（全部賬戶數量、可領取 SOL、選中數量等）後點擊「回收」，並完成簽名。完成後點「重新整理錢包」核對狀態。

<figure><img src="../../.gitbook/assets/05-bulk-list.png" alt="批次錢包列表"><figcaption><p>錢包列表：地址、賬戶數、可領取 SOL 與狀態</p></figcaption></figure>

{% hint style="danger" %}
1. 關閉非空賬戶會銷燬代幣/NFT，不可撤銷。
2. 回收金額與賬戶內代幣數量無關，只與關閉賬戶退回的租金有關。
3. 預估與實際可能略有差異。
4. 每個地址約需 0.00001 GAS，餘額需大於 0.001 SOL；推薦代付。
5. USDC 不會被回收。
{% endhint %}

## 結果與注意事項

* 狀態更新且 SOL 到賬（原地址或指定接收地址），可在 [Solscan](https://solscan.io) 核對。
* 服務費 5%；具體以頁面「費用」行為準。
* 與「當前錢包」模式共用同一套關閉賬戶邏輯，只是支援多私鑰批次。

## 常見問題

### Q: 可以把租金統一收到一個地址嗎？

**A:** 可以。填寫「接收地址」即可；不填則回到各對應賬戶。

### Q: 匯入錢包沒 SOL 還能回收嗎？

**A:** 可以，若開啟代付 Gas，並由代付錢包支付網路費。請保證代付錢包餘額充足。

### Q: 和「當前錢包」租金回收有什麼區別？

**A:** 同一頁面的兩個頁籤。當前錢包處理已連線錢包；批次模式可匯入多個私鑰一次處理。

## 連線 GTokenTool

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
