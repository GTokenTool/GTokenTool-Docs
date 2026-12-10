---
description: Sui 鏈放棄許可權：在管理代幣頁放棄增發或凍結許可權。
---

# Sui鏈放棄許可權教程

GTokenTool 的 Sui 代幣管理頁內建「放棄許可權」功能：開啟「管理代幣」，搜尋或選擇代幣後，切換到「放棄許可權」標籤，勾選要放棄的許可權並提交即可，不需要再進入其他頁面。放棄許可權是不可逆操作，提交前請確認代幣與許可權型別。

該操作**不收取服務費（費用 0 SUI）**，只需支付網路 Gas。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包內準備少量 SUI 支付網路 Gas。
3. 當前錢包需持有要放棄的許可權（增發 / 凍結）。

## 操作步驟

### 1. 開啟管理代幣並連線錢包

管理代幣：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角確認網路為「主網」，點選「連線錢包」，建議使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 搜尋或選擇代幣

在「搜尋代幣」輸入代幣地址點選「搜尋」，或直接在「我的代幣」裡點選要操作的代幣。

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="搜尋或選擇代幣"><figcaption><p>搜尋代幣或從「我的代幣」選擇</p></figcaption></figure>

### 3. 切換到「放棄許可權」並勾選許可權

點選頁面上方的「放棄許可權」標籤，頁面會顯示當前代幣地址與兩個開關：

* **放棄凍結許可權**
* **放棄增發許可權**

按需要勾選，核對後點擊「放棄選中許可權」。頁面會提示「此操作不可逆，請只放棄確定不再需要的許可權」。

<figure><img src="../.gitbook/assets/sui-manage-revoke-action.png" alt="管理代幣操作"><figcaption><p>管理代幣：對應標籤頁操作區</p></figcaption></figure>

### 4. 在錢包確認

在錢包彈窗中確認交易。費用為 0 SUI，僅需網路 Gas。

## 結果與注意事項

* 放棄許可權是**不可逆操作**：放棄增發許可權後無法再增發，放棄凍結許可權後無法再凍結/解凍地址。
* 只有持有對應許可權的錢包才能執行；許可權已轉出時無法操作。
* 提交前請確認代幣與許可權型別，避免誤放棄影響後續運營。
* 該操作服務費為 0 SUI，僅需網路 Gas。

## 常見問題

### Q: 放棄許可權入口在哪裡？

**A:** 開啟「管理代幣」，選擇代幣後點擊「放棄許可權」標籤即可，無需進入單獨頁面。

### Q: 放棄許可權後能恢復嗎？

**A:** 不能。鏈上許可權放棄後不可恢復，操作前請確認代幣與許可權型別。

### Q: 放棄增發許可權和凍結許可權有什麼區別？

**A:** 放棄增發後不能再鑄造新代幣；放棄凍結後不能再凍結或解凍地址。兩者可以分別放棄。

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
