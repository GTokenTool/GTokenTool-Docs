---
description: 用匯入錢包對 pump.fun 代幣持續下小額買單，自行控制金額區間、順序與間隔。
---

# Pump微量刷單教程

「微量刷單」會用匯入錢包對所選代幣反覆下小額買單。你可以設定單次買入金額區間、執行間隔、錢包順序，以及是否限制刷單輪數。是否出現在 Pump 首頁由平臺規則決定，工具不能保證曝光結果。執行期間請保持頁面開啟。

## 影片教程

{% embed url="https://youtu.be/0AH0olcxezI" %}

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation.md)），網路為 **Solana Mainnet**。
2. 仍可在所選交易平臺上交易的代幣地址（頁面預設平臺為 **Pump**；下拉還可看到 Raydium、PumpSwap、BonkFun 等選項）。
3. 用於刷單的匯入錢包，每個錢包自備買入金額、網路費，並按筆支付服務費。
4. **費用（以頁面當前顯示為準）**：費用 **0.001 SOL / 筆**，隨該筆買入一起扣除，由執行錢包支付。

## 操作步驟

### 1. 開啟微量刷單頁面

開啟：[https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

頁面標題為「微量刷單」。點選 **Connect** 連線錢包。

<figure><img src="../../.gitbook/assets/pump-micro-01-full.png" alt="微量刷單未連線整頁"><figcaption><p>未連線時的整頁：刷單代幣、錢包列表、刷單設定與空的執行日誌</p></figcaption></figure>

### 2. 選擇刷單代幣與交易平臺

在「01 刷單代幣」中按「請選擇或輸入代幣地址」填寫代幣，並確認交易平臺（截圖時為 **Pump**）。下拉選項包括 Raydium、Pump、PumpSwap、BonkFun、BoopFun、Moonit、Meteora、Orca 等。若代幣已離開聯合曲線，頁面可能無法繼續，需改選實際所在平臺。

<figure><img src="../../.gitbook/assets/pump-micro-02-token.png" alt="刷單代幣空輸入與平臺"><figcaption><p>填寫刷單代幣地址，並確認交易平臺（示例為 Pump）</p></figcaption></figure>

### 3. 匯入刷單錢包

在「02 錢包列表」點選「匯入錢包」。空狀態提示：還沒有匯入錢包，點「匯入錢包」新增。表格列包括：#、地址、SOL 餘額、刷單次數、操作。合計顯示地址數量、SOL 餘額、GTOKENTOOL 餘額。

{% hint style="warning" %}
請勿在聊天中貼上私鑰。匯入後可用重新整理核對餘額；餘額低於單筆金額加預留費用時，該錢包可能被跳過。
{% endhint %}

<figure><img src="../../.gitbook/assets/pump-micro-03-wallets-empty.png" alt="微量刷單錢包列表空狀態"><figcaption><p>匯入用於刷單的錢包；未匯入時列表為空</p></figcaption></figure>

### 4. 設定刷單引數

在「03 刷單設定」中配置（保持任務未開始）：

* **單次買入金額**：可設區間（頁面預設示例約 0.01～0.02）；兩者相同即為固定金額。可開關「隨機」。
* **執行間隔（秒）**
* **錢包執行順序**：「順序」或「隨機」
* **加礦工費(Gas)**：「預設」或「快速」等
* **刷單輪數**：關閉則持續執行至手動停止；開啟則可設輪數後自動停

未連線時按鈕為 **Connect**；連線並勾選錢包後，按頁面按鈕開始。費用顯示為 **0.001 SOL / 筆**。需要改引數時先停止，再重新開始。

<figure><img src="../../.gitbook/assets/pump-micro-04-settings.png" alt="刷單設定與費用"><figcaption><p>設定單次買入金額、執行間隔、錢包順序、Gas 與刷單輪數；費用為 0.001 SOL / 筆</p></figcaption></figure>

### 5. 檢視執行日誌

「執行日誌」在未執行時為 0。空表提示：每次執行都會帶著錢包、時間和交易雜湊出現在這裡。本教程只展示空日誌，不擷取真實雜湊。

<figure><img src="../../.gitbook/assets/pump-micro-05-log-empty.png" alt="空的執行日誌"><figcaption><p>未開始時的執行日誌為空；開始後會按筆顯示時間、錢包與雜湊</p></figcaption></figure>

## 結果與注意事項

* 每筆都是真實鏈上成交；關閉或重新整理頁面會中斷迴圈。
* 頁面提示約 0.01 SOL 起的單子才更可能被 Pump 首頁展示，且不保證上首頁。
* 某一筆失敗通常隻影響該筆，迴圈會在間隔後繼續；餘額不足的錢包可能被跳過。
* 這些錢包由你自己注資，鏈上仍可能被分析歸為一組。

## 常見問題

### Q: 微量刷單能保證出現在 Pump 首頁嗎？

**A:** 不能。首頁排序由 Pump 控制。重複小額買入只增加公開成交活躍度，不是結果保證。

### Q: 一筆的真實成本是多少？

**A:** 每筆 0.001 SOL 服務費，加上網路費與優先費；買入所用的 SOL 會變成該錢包裡的代幣，真正消耗的是費用與滑點。

### Q: 錢包餘額不夠會怎樣？

**A:** 頁面指南寫：低於單筆金額 + 預留費用時跳過該錢包並繼續下一個，整輪不因此中斷。

### Q: 私鑰會上傳嗎？

**A:** 按頁面說明，匯入錢包在瀏覽器本地解碼並簽名，只有簽名後的交易上鍊；請自行備份，不要把私鑰發給他人。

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
