---
description: Sui 鏈鎖定流動性：把 LP 代幣傳送到黑洞地址永久鎖定。
---

# Sui鏈鎖定流動性教程

鎖定流動性的做法是把流動性池的 LP 代幣傳送到黑洞地址，讓任何人事後都無法取回，從而向社群證明流動性不會被撤走。本教程以錢包直接傳送為例，操作前請確保網路正確、錢包餘額足夠支付 Gas。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝好 Sui Wallet 錢包（現名 Slush）並完成備份：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包內持有要鎖定的 LP 代幣（新增流動性後收到的新代幣）。
3. 錢包內準備足夠的 SUI 支付 Gas。
4. 確認黑洞地址：`0x0000000000000000000000000000000000000000000000000000000000000000`

## 操作步驟

### 1. 開啟錢包並選擇傳送

開啟錢包，點選 `send`，找到新增流動性後收到的 LP 代幣。

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. 選擇要傳送的 LP 代幣

選擇要鎖定的 LP 代幣，點選 `Next Step`。

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. 填寫黑洞地址

在傳送物件地址中填入黑洞地址（見準備事項），點選 `Next Step`。

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. 選擇數量並確認

選擇要傳送的數量（即鎖定的流動性比例），點選 `confirm`，在錢包中確認交易。

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**注意：此操作無法撤銷。** 傳送到黑洞地址的 LP 代幣永久無法取回。
{% endhint %}

## 結果與注意事項

* 交易確認後，LP 代幣進入黑洞地址，流動性即被永久鎖定。
* 鎖定**不可撤銷**，請確認代幣與數量後再簽名。
* 黑洞地址為全 0 地址，任何私鑰都無法控制；請核對地址無誤。
* 鎖定隻影響 LP 代幣的歸屬，不改變池子的交易功能。

## 常見問題

### Q: 鎖定後還能解鎖嗎？

**A:** 不能。黑洞地址沒有對應私鑰，傳送後永久無法取回。

### Q: 鎖定的比例怎麼控制？

**A:** 按傳送數量控制，傳送全部 LP 代幣即為 100% 鎖定，傳送一部分則鎖定對應比例。

### Q: 鎖定後池子還能交易嗎？

**A:** 可以。鎖定只限制 LP 代幣的贖回，不影響池子的正常兌換。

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
