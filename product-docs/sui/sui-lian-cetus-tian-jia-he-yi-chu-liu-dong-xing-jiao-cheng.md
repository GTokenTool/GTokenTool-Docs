---
description: Sui 鏈 Cetus 新增和移除流動性：在已有池子中增減倉位。
---

# Sui鏈 cetus 新增和移除流動性教程

本文演示在 Cetus 已有的流動池中新增或移除流動性。操作前請確認錢包已連線到正確的網路，且餘額足夠支付 Gas。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝好 Sui Wallet 錢包（現名 Slush）並完成備份：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包切換到主網，並準備足夠的 SUI 支付 Gas。
3. 準備要新增流動性的代幣，或已在池子中持有倉位。

## 操作步驟

### 1. 檢視池子

開啟 [https://app.cetus.zone/pools](https://app.cetus.zone/pools)：

{% embed url="https://app.cetus.zone/pools" %}

輸入指定的代幣地址，並點選「所有池」：

<figure><img src="../.gitbook/assets/image (465).png" alt=""><figcaption></figcaption></figure>

可以查詢到建立的池子資訊，點選該條目進入池子詳情頁：

<figure><img src="../.gitbook/assets/image (464).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (466).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. 增加流動性

一般直接使用預設滑點即可。選擇要新增的流動性數額，點選新增流動性，在彈出的錢包中確認交易後即可完成新增。

<figure><img src="../.gitbook/assets/image (469).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. 移除流動性

一般直接使用預設滑點，可以選擇指定移除數量（想收回的代幣數量），也可以按百分比移除。

選擇完成後點選下方按鈕，在錢包中確認交易後即可完成移除。

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## 結果與注意事項

* 錢包確認交易後，新增或移除會立即上鍊；可在 Cetus 池子頁面檢視倉位變化。
* 請確認錢包網路與池子網路一致，並保證餘額足夠支付 Gas。
* 本流程在 Cetus 第三方平臺完成，滑點、手續費等級與規則以 Cetus 頁面提示為準。
* 移除流動性前請確認數量與百分比，鏈上交易確認後不可撤銷。

## 常見問題

### Q: 新增流動性失敗怎麼辦？

**A:** 常見原因是餘額不足、網路不一致或滑點設定過低；補齊餘額、切換網路或適當調高滑點後重試。

### Q: 可以只移除一部分流動性嗎？

**A:** 可以。支援按指定數量或百分比移除。

### Q: 為什麼收到的代幣數量與預期不同？

**A:** 受池子價格與滑點影響，實際到賬以鏈上交易結果為準。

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
