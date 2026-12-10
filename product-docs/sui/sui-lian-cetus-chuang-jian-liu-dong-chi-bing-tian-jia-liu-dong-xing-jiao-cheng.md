---
description: Sui 鏈 Cetus 建立流動池：CLMM 池建立並注入初始流動性。
---

# Sui鏈 cetus 建立流動池並新增流動性教程

Cetus 是 Sui 生態中較大的去中心化交易所（DEX），採用類似 Uniswap V3 的機制，核心協議為 CLMM（集中流動性做市商）。本文演示在 Cetus 上建立流動池並注入初始流動性的完整流程。

注意：Cetus 無法建立 AMM 資金池，只能建立 CLMM 資金池。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝好 Sui Wallet 錢包（現名 Slush）並完成備份：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包內準備足夠的 SUI 支付 Gas。
3. 準備要組成代幣對的兩種代幣，並確認餘額足夠注入初始流動性。

<figure><img src="../.gitbook/assets/image (443).png" alt=""><figcaption></figcaption></figure>

## 操作步驟

### 1. 連線錢包

開啟 Cetus 官網：[https://app.cetus.zone/](https://app.cetus.zone/)，點選右上角「連線錢包」按鈕。

<figure><img src="../.gitbook/assets/image (448).png" alt=""><figcaption></figcaption></figure>

選擇你使用的錢包 App：

<figure><img src="../.gitbook/assets/Snipaste_2026-12-09_18-45-39.png" alt=""><figcaption></figcaption></figure>

連線成功後，右上角會顯示錢包地址。點選左上角的 **Earn** → **Pools**，或直接開啟 [https://app.cetus.zone/pools](https://app.cetus.zone/pools)：

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/image (449).png" alt=""><figcaption></figcaption></figure>

### 2. 進入建立池子頁面

<figure><img src="../.gitbook/assets/image (450).png" alt=""><figcaption></figcaption></figure>

### 3. 選擇代幣對

<figure><img src="../.gitbook/assets/image (452).png" alt=""><figcaption></figcaption></figure>

編輯代幣對：點選想更改的代幣即可選擇其他代幣，輸入代幣地址可以查詢；示例選擇 SUI 與 GToken（自建代幣）。

<figure><img src="../.gitbook/assets/image (453).png" alt=""><figcaption></figcaption></figure>

選擇完成後點選 continue 進入下一步：

<figure><img src="../.gitbook/assets/image (456).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (457).png" alt=""><figcaption></figcaption></figure>

### 4. 選擇存款數額並打入代幣到池子

指定存款數額，這部分代幣會在建立完成時打入池子：

<figure><img src="../.gitbook/assets/image (458).png" alt=""><figcaption></figcaption></figure>

點選建立：

<figure><img src="../.gitbook/assets/image (459).png" alt=""><figcaption></figcaption></figure>

核對剛剛設定的池子資訊，確認無誤後點擊按鈕：

<figure><img src="../.gitbook/assets/image (461).png" alt=""><figcaption></figcaption></figure>

點選後會彈出錢包交易確認：

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

確認交易後即可完成池子的建立和流動性新增：

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. 查詢新建的池子

回到第一步的頁面，輸入代幣地址並點選「所有池」。Cetus 前端一般需要約 3 分鐘顯示新池子：

<figure><img src="../.gitbook/assets/image (465).png" alt=""><figcaption></figcaption></figure>

可以查到剛剛建立的池子資訊：

<figure><img src="../.gitbook/assets/image (464).png" alt=""><figcaption></figcaption></figure>

## 結果與注意事項

* 確認交易後池子即建立成功，流動性會在交易確認時注入。
* Cetus 只能建立 CLMM 池；如需 AMM 池，請使用其他平臺。
* 新建池子在前端顯示可能有約 3 分鐘延遲，屬正常現象。
* 本流程在 Cetus 第三方平臺完成，Gas 與建池規則以 Cetus 頁面提示為準。

## 常見問題

### Q: 為什麼建立不了 AMM 池？

**A:** Cetus 只支援 CLMM 集中流動性池，不支援傳統 AMM 池；需要 AMM 池請使用支援 AMM 的平臺。

### Q: 建池後前端看不到池子？

**A:** Cetus 前端有約 3 分鐘延遲，稍等後重新搜尋代幣地址即可。

### Q: 存款數額會立刻進入池子嗎？

**A:** 會。建立交易確認時，指定數額的代幣會一併打入池子。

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
