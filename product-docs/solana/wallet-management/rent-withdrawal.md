---
description: 關閉當前錢包的代幣賬戶以回收租金；服務費為回收金額的 5%。
---

# Solana租金回收教程

在 Solana 上，每個代幣賬戶會鎖定約 **0.00204 SOL** 租金。GTokenTool 的**租金回收**工具可掃描並關閉空置或不再需要的代幣賬戶，把租金退回錢包。支援 Token-2022。頁面提供「當前錢包」與「批次匯入錢包」兩種模式；批次用法見[批次租金回收教程](rent-bulk-withdrawal.md)。

服務費為回收金額的 **5%**（約每賬戶 **0.0001 SOL**）。錢包餘額需大於 **0.001 SOL** 才能回收（用於支付網路費）。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 曾接收過代幣、存在空置或可關閉賬戶的錢包。
3. 錢包留有至少約 **0.001 SOL** 支付網路費。
4. 網路選擇 **Solana Mainnet**。演示截圖可能顯示「Connect」而未真正連線，實際請連線並選主網。

## 操作步驟

### 1. 開啟租金回收並連線錢包

開啟頁面：[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

選擇 **Solana Mainnet**，點選「Connect」。預設在「當前錢包」頁籤。

<figure><img src="../../.gitbook/assets/04-rent-top.png" alt="租金回收當前錢包"><figcaption><p>關閉賬戶-回收 Solana（當前錢包）</p></figcaption></figure>

### 2. 閱讀安全須知並篩選賬戶

務必先開啟「安全須知，請先看一遍」：

1. 回收空賬戶一般無影響，可放心領取對應租金。
2. **非空賬戶**回收會先燃燒 Token 或 NFT 再關閉，請確認已無價值。
3. 回收金額來自關閉賬戶本身，與賬戶內代幣數量無關（持有 1 個或 10 萬個，租金相同）。
4. 預估金額可能與實際略有差異，以成交為準。

<figure><img src="../../.gitbook/assets/04-rent-recovery-safety-notice.png" alt="安全須知"><figcaption><p>安全須知彈層</p></figcaption></figure>

可用篩選「全部 / 空置賬號」，再「全選」或逐項勾選。可開啟「回收空賬戶」以同時關閉空置賬戶。

### 3. 確認並簽名回收

核對「預計回收」與待關閉賬戶數後，按頁面按鈕發起回收，並在錢包中確認。費用行會提示本筆服務費為 5%。

<figure><img src="../../.gitbook/assets/04-rent-list.png" alt="代幣列表與回收空賬戶"><figcaption><p>代幣列表與「回收空賬戶」開關</p></figcaption></figure>

{% hint style="danger" %}
非空賬戶一旦燃燒不可撤銷。請再次確認列表中沒有仍有價值的代幣或 NFT。
{% endhint %}

### 4. 需要批次多個私鑰時

切換到「批次匯入錢包」頁籤（URL 會變為 `rentRecovery?mode=batch`），流程見批次教程。也可從[批次入口](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)進入（會跳轉到同一頁面的批次模式）。

<figure><img src="../../.gitbook/assets/04-rent-recovery-batch-mode.png" alt="批次匯入錢包頁籤"><figcaption><p>同一頁面的「批次匯入錢包」模式</p></figcaption></figure>

## 結果與注意事項

* 頁面提示回收成功，且錢包 SOL 增加，可在 [Solscan](https://solscan.io) 核對交易。
* 每個關閉賬戶約返還 **0.00204 SOL**，其中約 5% 為服務費。
* USDC 等規則以批次模式頁面提示為準；當前錢包模式請以列表可選賬戶為準。

## 常見問題

### Q: Solana 賬戶租金是什麼？

**A:** 每個代幣賬戶需鎖定一定 SOL 才能存續；關閉賬戶後，該租金可退回。

### Q: 空賬戶和非空賬戶有什麼區別？

**A:** 空賬戶餘額為 0，關閉即可取回租金。非空賬戶會先銷燬餘額再關閉，過程不可逆。

### Q: 為什麼提示餘額不足？

**A:** 錢包需大於約 0.001 SOL 以支付網路費。可先轉入少量 SOL 再試。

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
