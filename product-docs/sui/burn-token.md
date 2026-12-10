---
description: Sui 鏈燃燒代幣：在管理代幣頁銷燬持有的代幣。
---

# Sui鏈燃燒代幣教程

GTokenTool 的 Sui 代幣管理頁內建燃燒功能：開啟「管理代幣」，搜尋或選擇代幣後，切換到「燃燒代幣」標籤即可銷燬錢包裡的代幣份額，不需要再進入其他頁面。銷燬會永久減少總供應量，過程完全上鍊。

平臺服務費為 **1 SUI / 筆**，網路 Gas 另付。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包內至少準備 **2 SUI**：服務費 1 SUI，另需覆蓋網路 Gas。
3. 待銷燬的代幣需在當前連線的錢包中。

## 操作步驟

### 1. 開啟管理代幣並連線錢包

管理代幣：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角確認網路為「主網」，點選「連線錢包」，建議使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 搜尋或選擇代幣

在「搜尋代幣」輸入代幣地址點選「搜尋」，或直接在「我的代幣」裡點選要銷燬的代幣。

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="搜尋或選擇代幣"><figcaption><p>搜尋代幣或從「我的代幣」選擇</p></figcaption></figure>

### 3. 切換到「燃燒代幣」並填寫數量

點選頁面上方的「燃燒代幣」標籤，在「金額」中輸入要銷燬的代幣數量。

<figure><img src="../.gitbook/assets/sui-manage-burn-action.png" alt="管理代幣操作"><figcaption><p>管理代幣：對應標籤頁操作區</p></figcaption></figure>

### 4. 點選「燃燒」並在錢包確認

核對數量後點擊「燃燒」，在錢包彈窗中確認交易。頁面顯示費用 1 SUI。

### 5. 檢視結果

交易成功後頁面會顯示交易雜湊，點選雜湊可以前往 Suiscan 檢視銷燬結果。

## 結果與注意事項

* 頁面顯示交易雜湊，且能在 Suiscan 查到，即表示銷燬成功。
* 燃燒會**永久減少總供應量，不能撤銷**，請確認代幣與數量後再簽名。
* 需要持有對應代幣的許可權（TreasuryCap）才能銷燬；只能銷燬當前錢包持有的份額。
* 服務費為 **1 SUI / 筆**，網路 Gas 另付。

## 常見問題

### Q: 燃燒入口在哪裡？

**A:** 開啟「管理代幣」，搜尋或選擇代幣後，點選頁面上方的「燃燒代幣」標籤即可。

### Q: 銷燬代幣可以撤銷嗎？

**A:** 不可以。銷燬會永久減少供應量，交易確認後無法恢復，請仔細核對數量。

### Q: 為什麼提示沒有許可權？

**A:** 燃燒需要持有該代幣的 TreasuryCap（增發/燃燒許可權）。如果許可權已轉給其他地址或已放棄，就無法繼續操作。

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
