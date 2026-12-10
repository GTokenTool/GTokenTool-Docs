---
description: 在 Solana 上鎖定 SPL / Token-2022 或 LP 至指定時間；建立費 0.02 SOL，到期領取 0.0001 SOL。
---

# 建立鎖教程

GTokenTool 的**建立鎖**工具把指定數量的 SPL 或 Token-2022 代幣（含 LP）轉入專屬鎖倉賬戶，直到你設定的解鎖時間。鎖倉期間無法提前領取；這是**時間鎖**，不提供價格保護。

平臺服務費：**建立 0.02 SOL / 筆**（頁面：`費用: 0.02 SOL`），另付網路費與鎖倉賬戶租金。到期在**管理鎖**領取時再收 **0.0001 SOL** + 網路費。

{% hint style="info" %}
文件樹目前只有「建立鎖教程」一頁。本篇同時寫清**建立鎖**與**管理鎖**兩步；管理鎖入口：https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），網路 **Solana Mainnet**。
2. 錢包內有要鎖定的代幣或 LP，並預留 **0.02 SOL** + 租金 + 網路費。
3. 想好鎖名稱（會寫入鏈上後設資料）與**未來的**解鎖日期時間（按瀏覽器本地時間顯示）。
4. 確認可以接受：到期前**不能**取消、縮短或提前領取；解鎖為**一次性整筆**開放，不是按天釋放。

## 操作步驟

### A. 建立鎖

### 1. 開啟建立鎖頁面並連線錢包

開啟頁面：[https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

右上角確認中文與 **Solana Mainnet**，點選「Connect」。

<figure><img src="../../.gitbook/assets/lock-01-create-form.png" alt="建立鎖空態表單"><figcaption><p>建立鎖（未連線 / 費用: 0.02 SOL）</p></figcaption></figure>

### 2. 選擇代幣或 LP

在「代幣或 LP」中從列表選擇，或直接貼上鑄幣地址。確認可用餘額後再填數量。

### 3. 填寫鎖名稱、鎖定數量與解鎖日期

* **鎖名稱**：便於之後在管理鎖與鏈上記錄中識別。
* **鎖定數量**：按代幣個數填寫；可用 **25% / 50% / 75% / 100%** 快捷鍵，勿超過餘額。
* **解鎖日期**：選擇未來的日期與時間；到期前無法領取。

{% hint style="warning" %}
仔細核對本地時區下的解鎖時間。鎖倉無法縮短或取消；操作前請再確認數量與資產型別（代幣 vs LP）。
{% endhint %}

### 4. 簽名部署

確認費用行 **費用: 0.02 SOL** 後提交，在錢包中支付服務費、網路費與租金。代幣/LP 轉入鎖倉賬戶。儲存交易簽名。

### B. 管理鎖（到期領取）

### 5. 開啟管理鎖並連線**同一**建立錢包

開啟頁面：[https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/lock-02-manage-form.png" alt="管理鎖空態列表"><figcaption><p>管理鎖（請連線錢包 / 費用: 免費）</p></figcaption></figure>

換一個錢包看不到同一批記錄。檢視與篩選**免費**；狀態一般為鎖定中 / 可領取 / 已領取。

### 6. 查詢目標鎖倉

可按代幣或 LP 地址搜尋，並按代幣鎖、LP 鎖與狀態篩選。核對鎖定數量與解鎖日期；只有顯示「可領取」時才能領取——到期不會自動把資產轉回錢包。

### 7. 到期後領取

點選領取並在錢包確認。領取轉賬收取 **0.0001 SOL** + 網路費。資產回到該鎖對應的收款錢包；儲存新交易簽名並重新整理列表確認狀態變為已領取。

## 結果與注意事項

* 可鎖：錢包中的任意 SPL / Token-2022，**包括 LP**（鎖 LP 可證明到期前無法撤池）。
* 解鎖規則：懸崖式一次性解鎖，不是線性歸屬。
* 交易失敗不收取建立服務費（以頁面與鏈上結果為準）。
* 若目標是永久放棄撤池而非定時解鎖，請改用[燃燒流動性](../liquidity-management/burn-liquidity.md)。

## 常見問題

### Q: 到期前可以取回嗎？

**A:** 不可以。也不能取消或縮短鎖倉。

### Q: 解鎖是分批釋放的嗎？

**A:** 不是。到點後整筆一次開放領取。

### Q: 可以鎖定 LP 嗎？

**A:** 可以。LP 按普通 SPL 流程鎖定。

### Q: 費用多少？

**A:** 建立 **0.02 SOL** + 租金與網路費；領取 **0.0001 SOL** + 網路費。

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
