---
description: Sui 鏈批次歸集：多個錢包的資產歸集到一個地址。
---

# Sui鏈批次歸集教程

GTokenTool 批次分發的「多轉一」模式用於把**多個錢包**裡的資產歸集到**一個目標地址**。匯入源錢包私鑰、填寫歸集接收地址即可批次執行，適合收回分散在各錢包中的 SUI 或代幣。

平臺服務費為 **0.1 SUI / 源錢包**，網路 Gas 另付。每個源錢包至少需要 0.102 SUI（0.1 服務費 + 0.002 Gas 預留），低於該餘額的錢包會被跳過。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 待歸集錢包的私鑰（每行一個）。
3. 歸集接收地址（所有源錢包的資產都會發送到這裡）。
4. 每個源錢包預留少量 SUI 支付 Gas 與服務費。

## 操作步驟

### 1. 開啟多轉一頁面

批次歸集：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

右上角確認網路為「主網」，也可以在右側「本模組」從其他模式切換過來。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 選擇代幣並填寫歸集接收地址

* **代幣**：選擇要歸集的 SUI 或具體代幣；
* **歸集接收地址**：所有錢包歸集的代幣都會發送到這裡；
* **每個錢包歸集數量**：不填預設全部；留空時原生 SUI 會先扣掉 Gas。

<figure><img src="../.gitbook/assets/batch-collect-settings.png" alt="歸集設定"><figcaption><p>歸集設定：代幣、接收地址、每個錢包數量</p></figcaption></figure>

### 3. 確認服務費

服務費按源錢包收取（0.1 SUI / 個），並隨該錢包的歸集交易一起支付。頁面會顯示預計服務費總額；餘額不足、被跳過或失敗的錢包不收費。

<figure><img src="../.gitbook/assets/batch-collect-fee.png" alt="服務費"><figcaption><p>服務費：0.1 SUI / 源錢包</p></figcaption></figure>

### 4. 匯入來源錢包

在「匯入來源錢包」中每行貼上一個私鑰，或上傳檔案；支援 `suiprivkey…`、Base64 或 Hex 格式。私鑰只在本地記憶體中用於簽名，不上傳、不寫入瀏覽器儲存。

<figure><img src="../.gitbook/assets/batch-collect-import.png" alt="匯入來源錢包"><figcaption><p>匯入來源錢包：私鑰僅本地簽名</p></figcaption></figure>

### 5. 開始歸集

點選「開始歸集」，逐批在本地簽名併發送；頁面會顯示識別到的錢包數量與執行結果。

## 結果與注意事項

* 歸整合功後，接收地址餘額增加，並能在 Suiscan 查到對應交易。
* 服務費為 **0.1 SUI / 源錢包**；每個源錢包至少需要 0.102 SUI，低於該餘額會被跳過。
* 原生 SUI 會模擬真實 Gas 並精確扣除，目標是把源錢包餘額掃到 0。
* 只有成功發起歸集交易的錢包才收費；餘額不足、被跳過或失敗的錢包不收費。
* 私鑰僅本地使用，仍建議使用專門的臨時錢包，先小額試跑再批次操作。

## 常見問題

### Q: 歸集後源錢包餘額是 0 嗎？

**A:** 歸集原生 SUI 時會模擬 Gas 並精確扣除，目標是把源錢包餘額掃到 0。

### Q: 為什麼有些錢包被跳過？

**A:** 源錢包餘額低於 0.102 SUI（服務費 + Gas 預留）時會被跳過；補齊餘額後重試即可。

### Q: 私鑰會上傳嗎？

**A:** 不會。私鑰只在本頁記憶體中用於本地簽名，不上傳、不寫入瀏覽器儲存。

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
