---
description: Sui 鏈鑄造代幣：在管理代幣頁給已發行代幣增發。
---

# Sui鏈鑄造代幣教程

GTokenTool 的 Sui 代幣管理頁內建鑄造功能：開啟「管理代幣」，搜尋或選擇代幣後，直接切換到「鑄造代幣」標籤即可增發，不需要再進入其他頁面。可以給多個地址一次增發，適合獎勵分發與補充流動性。

平臺服務費為 **1 SUI / 筆**（以頁面顯示為準），網路 Gas 另付。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包內至少準備 **2 SUI**：服務費 1 SUI，另需覆蓋網路 Gas。
3. 當前錢包需要持有該代幣的增發許可權（TreasuryCap）。

## 操作步驟

### 1. 開啟管理代幣並連線錢包

管理代幣：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角確認網路為「主網」，點選「連線錢包」，建議使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 搜尋或選擇代幣

在「搜尋代幣」輸入代幣地址，點選「搜尋」；也可以直接在「我的代幣」裡點選要操作的代幣。

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="搜尋或選擇代幣"><figcaption><p>搜尋代幣或從「我的代幣」選擇</p></figcaption></figure>

### 3. 切換到「鑄造代幣」並填寫地址與數量

選中代幣後，點選頁面上方的「鑄造代幣」標籤。在編輯區按行填寫「地址,數量」，也可以點「上傳檔案」匯入；數量可以點「自動新增數量」統一補齊。

<figure><img src="../.gitbook/assets/sui-manage-mint-action.png" alt="管理代幣操作"><figcaption><p>管理代幣：對應標籤頁操作區</p></figcaption></figure>

### 4. 點選「鑄造」並在錢包確認

核對地址與數量（注意代幣精度），點選鑄造按鈕，在錢包彈窗中確認交易並支付費用。

### 5. 檢視結果

交易成功後頁面會顯示交易雜湊，點選雜湊可以前往 Suiscan 檢視交易與增髮結果。

## 結果與注意事項

* 頁面顯示交易雜湊，且能在 Suiscan 查到該筆交易，即表示增發成功。
* 只有持有增發許可權（TreasuryCap）的錢包才能鑄造；許可權已放棄或轉出時無法操作。
* 增發數量按代幣精度換算，填寫前請核對精度，避免多發或少發。
* 服務費以頁面顯示為準（當前 1 SUI / 筆），網路 Gas 另付。

## 常見問題

### Q: 鑄造入口在哪裡？

**A:** 開啟「管理代幣」，搜尋或選擇代幣後，點選頁面上方的「鑄造代幣」標籤即可，無需進入單獨頁面。

### Q: 可以給多個地址一次增發嗎？

**A:** 可以。按行填寫「地址,數量」，每行一個地址，一次簽名完成。

### Q: 為什麼鑄造按鈕不可用？

**A:** 常見原因是未選擇代幣、未連線錢包，或當前錢包沒有該代幣的增發許可權。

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
