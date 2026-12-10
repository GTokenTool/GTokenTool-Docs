---
description: Sui 鏈更新代幣資訊：在管理代幣頁修改名稱、符號與 Logo。
---

# Sui鏈更新代幣資訊教程

GTokenTool 的 Sui 代幣管理頁內建「更改資訊」功能：開啟「管理代幣」，搜尋或選擇代幣後，切換到「更改資訊」標籤即可修改名稱、符號、Logo 與簡介，不需要再進入其他頁面。能否修改取決於代幣是否保留後設資料修改許可權。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包內準備少量 SUI 支付網路 Gas。
3. 當前錢包需持有該代幣的後設資料修改許可權。

## 操作步驟

### 1. 開啟管理代幣並連線錢包

管理代幣：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角確認網路為「主網」，點選「連線錢包」，建議使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 搜尋或選擇代幣

在「搜尋代幣」輸入代幣地址點選「搜尋」，或直接在「我的代幣」裡點選要修改的代幣。選中後，基本資訊區會顯示代幣名稱、建立地址、發行總量與各項許可權。

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="搜尋或選擇代幣"><figcaption><p>搜尋代幣或從「我的代幣」選擇</p></figcaption></figure>

### 3. 切換到「更改資訊」

點選頁面上方的「更改資訊」標籤。如果代幣的「後設資料修改權」顯示為未持有，該標籤不會出現，無法修改。

### 4. 修改資訊並確認

在「更改資訊」中修改需要更新的內容（名稱、符號、Logo、簡介等），核對後點擊確認，在錢包彈窗中籤名並支付 Gas。

### 5. 檢視結果

交易成功後頁面會顯示交易雜湊，點選雜湊可以前往 Suiscan 檢視更新結果。

## 結果與注意事項

* 頁面顯示交易雜湊，且能在 Suiscan 查到，即表示更新成功。
* 能否修改取決於代幣的後設資料許可權；許可權已放棄或轉出時，頁面不會顯示「更改資訊」。
* 名稱、符號等後設資料會同步到錢包與區塊瀏覽器的展示，修改後可能需要重新整理快取。
* 需支付網路 Gas，具體以頁面提示為準。

## 常見問題

### Q: 更改資訊入口在哪裡？

**A:** 開啟「管理代幣」，選擇代幣後點擊「更改資訊」標籤即可；若沒有該標籤，說明當前錢包不持有後設資料修改權。

### Q: 可以修改哪些資訊？

**A:** 通常包括名稱、符號、Logo 與簡介，具體以「更改資訊」表單裡可編輯的欄位為準。

### Q: 修改後錢包裡沒變化？

**A:** 錢包與瀏覽器可能快取了舊圖示或名稱，等待一段時間或重新匯入代幣後即可更新。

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
