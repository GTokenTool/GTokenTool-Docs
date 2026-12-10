---
description: Solana 批次歸集：把多個錢包裡的 SOL 或代幣集中到一個收款地址。
---

# Solana批次歸集教程

GTokenTool 的批次歸集工具用於把**多個錢包**中的 SOL 或 SPL 代幣轉到**同一個收款地址**。匯入待歸集錢包後，可按「傳送全部 / 歸集數量 / 保留餘額」選擇方式，再批次執行，減少逐個轉賬的操作。

平臺服務費為 **0.0005 SOL / 地址**（按實際歸集的地址計）。頁面說明中，大約每筆交易可打包約 **8** 個 SOL 錢包，或約 **5** 個代幣錢包；具體以提交前頁面提示為準。

## 影片教程

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），用於連線頁面與核對結果。
2. 待歸集錢包的私鑰（或已儲存在「本地錢包助手」中的錢包），以及最終收款地址。
3. 各發送錢包留夠少量 SOL 支付網路費；服務費按歸集地址收取。
4. 網路選擇 **Mainnet（Main）**。演示截圖可能仍顯示「Connect」，實際請連線並選主網。
5. 匯入私鑰前建議使用金額較小、專用於歸集的錢包；私鑰只在前端簽名，不會上傳伺服器，但仍請自行做好裝置與環境安全。

## 操作步驟

### 1. 開啟批次歸集頁面

開啟頁面：[https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

右上角選擇 **Solana Mainnet**，按需點選「Connect」連線錢包。

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="批次歸集頁面上部"><figcaption><p>批次歸集：收款設定與錢包列表</p></figcaption></figure>

### 2. 填寫收款地址與歸集代幣

* **收款地址**：歸集後資產進入的地址，務必核對。
* **代幣 Mint**：要歸集的代幣地址；**留空則歸集 SOL**。支援 Token-2022（含手續費類代幣），說明以頁面提示為準。

### 3. 匯入待歸集錢包

在錢包列表中點選「匯入錢包」。可選：

* **本地錢包助手**：使用本機已儲存的錢包
* **手動匯入**：貼上或上傳私鑰（每行一個）

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="匯入錢包選單"><figcaption><p>匯入錢包入口</p></figcaption></figure>

首次手動匯入時，頁面會彈出安全說明：私鑰僅在本地用於簽名，不會被平臺儲存；Web3 環境仍有風險，建議用專用小額錢包，並確認訪問的是官方站點。

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="匯入安全提示"><figcaption><p>匯入前的安全提示</p></figcaption></figure>

在匯入彈窗中貼上私鑰或上傳檔案，可選擇是否同時儲存到本地錢包助手，然後確認匯入。

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="手動匯入錢包彈窗"><figcaption><p>手動匯入錢包</p></figcaption></figure>

匯入後列表會顯示地址、SOL 餘額等。可用「重新整理」更新余額，用刪除去掉不需要的錢包。

### 4. 選擇歸集方式

在「選擇歸集方式」中任選其一（不要同時衝突設定）：

* **傳送全部 / 歸集全部**：儘量轉出該代幣（或 SOL）的全部可用餘額
* **歸集數量**：每個錢包轉出固定數量
* **保留餘額**：每個錢包留下指定數量，其餘轉出

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="歸集方式傳送全部"><figcaption><p>歸集方式：傳送全部</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="歸集方式指定數量或保留餘額"><figcaption><p>歸集方式：歸集數量 / 保留餘額（費用 0.0005 SOL / 地址）</p></figcaption></figure>

### 5. 勾選錢包並執行歸集

勾選要參與的錢包，點選「歸集」。系統會再次讓你確認收款地址——**鏈上不可逆，請仔細核對**。確認後等待執行完成；可用重新整理檢視餘額是否已到收款地址。

{% hint style="warning" %}
請確認收款地址無誤後再執行。私鑰僅在前端用於簽名；若擔心安全，請使用新錢包、小額試跑後再批次操作。
{% endhint %}

## 結果與注意事項

* 列表餘額下降、收款地址餘額增加，並在 Solscan 能查到對應交易，即表示歸整合功。
* 費用為 **0.0005 SOL / 地址**；打包規模約每筆 8 個 SOL 錢包或 5 個代幣錢包，以頁面為準。
* 傳送錢包 SOL 不足付網路費時，該地址可能失敗，可補 SOL 後重試失敗項。

## 常見問題

### Q: 為什麼部分地址歸集失敗？

**A:** 常見原因是該錢包 SOL 不夠付網路費，或當時網路擁堵。給失敗地址補少量 SOL 後重新整理再試。

### Q: 私鑰會不會被平臺儲存？

**A:** 不會。簽名在前端完成，平臺不儲存私鑰。仍建議使用專用小額錢包，並確認網址為官方站點。

### Q: 可以歸集 Token-2022 嗎？

**A:** 可以，頁面支援 Token-2022（含手續費代幣）；具體相容說明以表單旁提示為準。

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
