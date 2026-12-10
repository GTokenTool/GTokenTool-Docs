---
description: 將當前錢包或匯入錢包中的代幣遷移到目標地址；服務費約 0.001 SOL/錢包。
---

# Solana遷移資產教程

GTokenTool 的**錢包資產遷移**工具用於把源錢包中的代幣轉移到目標接收地址。支援**單錢包**（當前連線錢包）與**多錢包**（匯入後批次遷移）。適合換錢包、歸集或風險隔離。

平臺按頁面臨時顯示收費：**約 0.001 SOL / 錢包**（幫助說明為每遷出一個代幣賬戶 0.001 SOL，頁面按 0.001 SOL/錢包預估）。若接收方尚無對應代幣賬戶，傳送方還需為每個賬戶支付約 **0.00204 SOL** 租金。本工具**不關閉**空代幣賬戶、**不退回**租金。

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 源錢包中有足夠 SOL：覆蓋服務費、網路費，以及接收方新建代幣賬戶的租金。
3. 準確的接收地址（請反覆核對，鏈上轉賬不可逆）。
4. 網路選擇 **Solana Mainnet**。演示截圖可能顯示「Connect」而未真正連線，實際請連線錢包並選主網。

## 操作步驟

### 1. 開啟遷移頁面並連線錢包

開啟頁面：[https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

右上角選擇 **Solana Mainnet**，點選「Connect」連線錢包。

<figure><img src="../../.gitbook/assets/03-migrate-source.png" alt="單錢包資產遷移"><figcaption><p>來源錢包：單錢包 / 多錢包</p></figcaption></figure>

### 2. 單錢包：勾選資產並填寫接收地址

預設「單錢包」模式會掃描當前連線錢包。可點「重新整理列表」，用「全選」或逐項勾選；需要時可開啟「包含轉移 SOL」。

在「請輸入接收地址」中填入目標地址。底部會彙總已選中錢包數、Token 數量與預估費用。

<figure><img src="../../.gitbook/assets/03-migrate-list.png" alt="代幣列表"><figcaption><p>重新整理列表、勾選資產與「包含轉移 SOL」</p></figcaption></figure>

### 3. 多錢包：匯入後再遷移（可選）

切換到「多錢包」，點選「匯入錢包」，可選：

* **本地錢包助手**
* **手動匯入錢包**

手動匯入時，按行貼上私鑰，或上傳檔案；系統會去重。也可勾選「同時儲存到本地錢包助手」。

<figure><img src="../../.gitbook/assets/03-migrate-assets-multi-wallet.png" alt="多錢包模式"><figcaption><p>多錢包模式：匯入錢包後批次遷移</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/03-migrate-assets-import-menu.png" alt="匯入錢包選單"><figcaption><p>匯入選單：本地錢包助手 / 手動匯入錢包</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/03-migrate-assets-import-modal.png" alt="匯入錢包彈窗"><figcaption><p>手動匯入：每行一個私鑰，可上傳檔案</p></figcaption></figure>

{% hint style="warning" %}
私鑰僅在本地用於簽名。涉及私鑰的操作完成後，建議更換錢包；切勿在不可信環境貼上私鑰。
{% endhint %}

### 4. 核對費用並確認遷移

確認接收地址與勾選資產無誤後，點選遷移相關按鈕並在錢包中確認簽名。實際網路費用可能略有波動，以鏈上結果為準。

<figure><img src="../../.gitbook/assets/03-migrate-receive.png" alt="接收地址與費用"><figcaption><p>接收地址、彙總與費用，Connect 後簽名</p></figcaption></figure>

## 結果與注意事項

* 目標地址能在 [Solscan](https://solscan.io) 看到對應資產到賬，即表示遷移成功。
* 費用以頁面底部提示為準（約 0.001 SOL/錢包；接收方新建 ATA 約 0.00204 SOL/個，由傳送方支付）。
* 遷移只做資產劃轉，不改變代幣合約許可權；也不會關閉空賬戶或退租金。若要回收租金，請使用[租金回收](rent-withdrawal.md)。

## 常見問題

### Q: 遷移會影響代幣許可權或空投權益嗎？

**A:** 一般不會。只是把持倉轉到新地址；合約與許可權配置不變。只要未銷燬/未賣出，持倉相關權益仍跟地址走。

### Q: 為什麼預估費用和實際不一致？

**A:** 接收方缺少代幣賬戶時會多付租金；網路費也會波動。請以交易執行後為準。

### Q: 能順便關掉空賬戶拿回租金嗎？

**A:** 本工具不會關閉空賬戶。請到租金回收頁面處理。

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
