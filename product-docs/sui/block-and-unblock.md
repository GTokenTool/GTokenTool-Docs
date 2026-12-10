---
description: Sui 鏈拉黑與解除拉黑：在管理代幣頁凍結或解凍賬戶。
---

# Sui鏈拉黑&解除拉黑教程

GTokenTool 的 Sui 代幣管理頁內建凍結與解凍功能：開啟「管理代幣」，搜尋或選擇代幣後，切換到「凍結賬戶 / 解凍賬戶」標籤即可把地址加入或移出黑名單，也支援全域性拉黑/解除全域性拉黑，不需要再進入其他頁面。

前提是代幣在發行時開啟了黑名單功能，且管理錢包持有對應的凍結許可權。平臺服務費為 **1 SUI / 筆**，網路 Gas 另付。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包內至少準備 **2 SUI**：服務費 1 SUI，另需覆蓋網路 Gas。
3. 代幣必須在發行時開啟「黑名單」功能，且當前錢包持有凍結許可權。

## 操作步驟

### 1. 開啟管理代幣並連線錢包

管理代幣：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角確認網路為「主網」，點選「連線錢包」，建議使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 搜尋或選擇代幣

在「搜尋代幣」輸入代幣地址點選「搜尋」，或直接在「我的代幣」裡點選要操作的代幣。

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="搜尋或選擇代幣"><figcaption><p>搜尋代幣或從「我的代幣」選擇</p></figcaption></figure>

### 3. 凍結賬戶（拉黑地址）

點選「凍結賬戶」標籤，在「地址」中輸入要拉黑的地址：

* **拉黑**：把該地址加入黑名單
* **全域性拉黑**：一次限制該代幣的全部轉賬，適合緊急止損
* **解除全域性拉黑**：恢復全域性轉賬

<figure><img src="../.gitbook/assets/sui-manage-freeze-action.png" alt="管理代幣操作"><figcaption><p>管理代幣：對應標籤頁操作區</p></figcaption></figure>

核對地址後點擊對應按鈕，在錢包彈窗中確認交易（費用 1 SUI）。

### 4. 解凍賬戶（解除拉黑）

點選「解凍賬戶」標籤，輸入要解除拉黑的地址，點選「解除拉黑」，在錢包中確認。

<figure><img src="../.gitbook/assets/sui-manage-unfreeze-action.png" alt="管理代幣操作"><figcaption><p>管理代幣：對應標籤頁操作區</p></figcaption></figure>

### 5. 檢視結果

操作成功後頁面會顯示交易雜湊，點選雜湊可以前往 Suiscan 檢視交易結果。

## 結果與注意事項

* 操作成功會顯示交易雜湊，且能在 Suiscan 查到對應交易。
* 被拉黑的地址無法轉入或轉出該代幣；解除後恢復正常。
* 只有發行時開啟黑名單、且管理錢包持有凍結許可權的代幣才能執行。
* 服務費為 **1 SUI / 筆**（以頁面顯示為準），網路 Gas 另付；全域性拉黑與普通拉黑分別計費。

## 常見問題

### Q: 拉黑入口在哪裡？

**A:** 開啟「管理代幣」，選擇代幣後點擊「凍結賬戶」或「解凍賬戶」標籤即可，無需進入單獨頁面。

### Q: 為什麼提示不能拉黑？

**A:** 代幣必須在發行時開啟「黑名單」功能，且當前錢包要持有凍結許可權；兩者缺一不可。

### Q: 拉黑後還能恢復嗎？

**A:** 可以。切換到「解凍賬戶」，輸入該地址提交一次即可。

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
