---
description: 在 SOL 與 WSOL 之間 1:1 互轉；頁面標註限時免費，解包僅支援全額。
---

# WSOL兌換教程

GTokenTool 的 **WSOL 兌換**工具用於原生 SOL 與 Wrapped SOL（WSOL）互轉，比例 **1 SOL = 1 WSOL**，不經過 AMM、無滑點。適合需要 WSOL 參與 DeFi、做市或批次交易的場景。

頁面費用標註為**限時免費**（服務費無）。首次將 SOL 包裝為 WSOL 時，會自動建立 WSOL 代幣賬戶，約鎖定 **0.00204 SOL** 租金；解包並關閉賬戶時退回。因機制限制，**WSOL → SOL 只能全額兌換**。

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 包裝時準備足夠 SOL（含將要包裝的數量、租金與網路費）；解包時錢包內需有 WSOL。
3. 網路選擇 **Solana Mainnet**。演示截圖可能顯示「Connect」而未真正連線，實際請連線並選主網。

## 操作步驟

### 1. 開啟 WSOL 兌換並連線錢包

開啟頁面：[https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

預設方向為 **SOL → WSOL**。

<figure><img src="../../.gitbook/assets/08-wsol-top.png" alt="WSOL 包裝表單"><figcaption><p>包裝方向：SOL 在上、WSOL 在下</p></figcaption></figure>

### 2. 輸入數量並確認包裝

輸入金額，或使用 **25% / 50% / 75% / MAX**。核對匯率為 1:1 後，點選連線/確認並在錢包簽名。

<figure><img src="../../.gitbook/assets/08-wsol-bottom.png" alt="確認包裝"><figcaption><p>1 SOL = 1 WSOL；確認後簽名</p></figcaption></figure>

### 3. 切換為解包（WSOL → SOL）

點選中間的「兌換」箭頭，切換到 WSOL → SOL。百分比按鈕會隱藏；頁面始終提示：WSOL 兌換 SOL 只能全額兌換。

<figure><img src="../../.gitbook/assets/08-wsol-unwrap-direction.png" alt="WSOL 解包方向"><figcaption><p>切換為 WSOL → SOL（僅全額）</p></figcaption></figure>

{% hint style="warning" %}
解包只能全額。若只想轉出部分 WSOL，請先在其他工具處理，或只包裝你需要的數量。
{% endhint %}

### 4. 確認解包

確認後簽名。解包成功且關閉 WSOL 賬戶時，此前鎖定的租金會退回。

## 結果與注意事項

* 錢包中 SOL/WSOL 餘額按預期變化，可在 [Solscan](https://solscan.io) 核對。
* 費用以頁面「限時免費」為準；網路費仍由鏈上收取。
* 首次包裝的約 0.00204 SOL 租金在關閉 WSOL 賬戶（全額解包）時退回。

## 常見問題

### Q: 會有滑點嗎？

**A:** 不會。這是 1:1 包裝/解包，不經過 AMM。

### Q: 為什麼解包不能只換一部分？

**A:** 由 WSOL 賬戶機制決定，頁面要求全額兌換。

### Q: 包裝時為什麼 SOL 少了一點？

**A:** 除包裝數量外，首次建立 WSOL 賬戶需要約 0.00204 SOL 租金，另加網路費。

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
