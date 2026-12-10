---
description: Sui 鏈市值管理機器人：批次錢包自動買賣、刷量、拉盤。
---

# Sui鏈市值管理機器人教程

GTokenTool 的 Sui 市值機器人用批次錢包按設定間隔自動買入、賣出或刷交易量，支援拉盤、砸盤與刷量三種模式。先匯入錢包、選好基礎代幣與目標代幣、設定好引數，再啟動即可。

平臺服務費為每筆鏈上交易 **0.02 SUI**，網路 Gas 另付。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 一臺電腦或一部手機。
2. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
3. 要進行批次交易的錢包私鑰。
4. 批次交易所需的代幣。
5. 錢包內準備充足的 SUI 與底池代幣，數量不足會導致交易失敗。

## 操作步驟

### 1. 開啟市值機器人並連線錢包

市值機器人：[https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

進入頁面後，右上角確認網路為「主網」，點選「連線錢包」，建議使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 選擇代幣對

<figure><img src="../.gitbook/assets/sui-market-pair.png" alt="代幣對"><figcaption><p>代幣對：基礎代幣與目標代幣</p></figcaption></figure>

**基礎代幣（價值幣）：**&#x70B9;擊基礎代幣區域，在彈窗中選擇 SUI、USDC 或 USDT：

<figure><img src="../.gitbook/assets/sui-market-base-select.png" alt="選擇基礎代幣"><figcaption><p>基礎代幣：SUI / USDC / USDT</p></figcaption></figure>

**目標代幣：**&#x70B9;擊目標代幣區域，在彈窗中輸入完整的 Sui 代幣型別（格式 `0x…::module::SYMBOL`，例如 `0x0eab…369c::echo::ECHO`），搜尋後選擇。需要先連線錢包才能搜尋鏈上代幣。

<figure><img src="../.gitbook/assets/sui-market-target-select.png" alt="選擇目標代幣"><figcaption><p>目標代幣：輸入完整代幣型別後搜尋</p></figcaption></figure>

### 3. 選擇模式並設定引數

* **買入（拉盤）：**&#x76EE;標價格要高於當前價格；金額為花費的 SUI 數量。
* **賣出（砸盤）：**&#x76EE;標價格要低於當前價格；金額為要出售的代幣數量。
* **刷交易量：**&#x968F;機買入和賣出，可設定買入/賣出機率、金額與最小閾值。

<figure><img src="../.gitbook/assets/sui-market-sell.png" alt="賣出模式引數"><figcaption><p>賣出（砸盤）模式引數</p></figcaption></figure>

<figure><img src="../.gitbook/assets/sui-market-volume.png" alt="刷交易量模式引數"><figcaption><p>刷交易量模式引數</p></figcaption></figure>

執行引數說明：

* **執行間隔：**&#x6BCF;次買入或賣出之間的間隔秒數。
* **滑點：**&#x6BCF;筆交易可接受的最大磨損；新上線代幣建議適當提高。
* **DEX 選擇：**&#x9009;擇對應的池子型別，否則可能交易失敗。
* **GAS：**&#x9ED8;認約 0.01 SUI，快速約 0.02 SUI，也可自定義。
* **進階設定：**&#x591A;執行緒（錢包間競爭，可能少量失敗）、最高買入限額、刷單輪數等，按需展開。

### 4. 匯入機器人錢包

點選右側「機器人錢包」標籤（或「管理錢包」），點選「匯入錢包」：

* 匯入已有錢包私鑰，或批次生成一批新錢包；
* 匯入後可「重新整理錢包」更新余額、「全部刪除」清空；
* 只有勾選的錢包會參與交易。

<figure><img src="../.gitbook/assets/sui-market-wallet-panel.png" alt="機器人錢包"><figcaption><p>機器人錢包：匯入錢包並勾選參與交易</p></figcaption></figure>

### 5. 開始執行

回到「市值機器人」標籤，勾選錢包後點擊「開始」，執行日誌會即時輸出；需要停止時點「停止」。每次執行會儲存一條執行記錄。

<figure><img src="../.gitbook/assets/sui-market-log.png" alt="執行日誌"><figcaption><p>執行日誌：開始 / 停止、日誌與當前價格</p></figcaption></figure>

## 結果與注意事項

* 日誌顯示成功，且能在 Suiscan 查到對應交易，即表示該筆交易已上鍊。
* 滑點、目標價格、Gas 與多執行緒都會影響成功率；新上線代幣建議先小額測試。
* 私鑰僅在前端簽名，平臺不儲存；使用後建議及時更換錢包。
* 服務費為 **0.02 SUI / 筆**，網路 Gas 另付，以頁面顯示為準。
* 切換到其他瀏覽器標籤、最小化視窗、電腦休眠或鎖屏可能延遲執行；關閉頁面會停止後續交易。

## 常見問題

### Q: 為什麼目標代幣搜不到？

**A:** 需要輸入完整的 Sui 代幣型別（`0x…::module::SYMBOL`），不是隻有地址；同時要先連線錢包才能搜尋。

### Q: 為什麼交易一直失敗？

**A:** 常見原因是滑點過低、Gas 不足、選錯 DEX 池子，或錢包餘額不足；適當提高滑點與 Gas 後重試。

### Q: 私鑰安全嗎？

**A:** 私鑰只在本地參與簽名，平臺不上傳；仍建議使用專用小額錢包，操作完成後及時更換。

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
