---
description: Sui 鏈建立 Cetus 流動性池：選擇代幣對、初始價格與加池數量。
---

# Sui鏈建立 Cetus 穩定池教程

GTokenTool 的建立流動性工具可以在 Cetus 上為代幣建立流動性池：先連線錢包並選好基礎代幣與報價代幣，填入初始價格和加池數量，確認後在錢包中籤名即可完成建池並注入流動性。

平臺服務費為 **1 SUI / 筆**，Cetus 官方建池費用與網路 Gas 另付。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 錢包內準備 **兩種代幣**（基礎代幣與報價代幣）及足夠的 SUI。
3. 確認錢包裡兩種代幣餘額都足夠，否則會新增失敗。

## 操作步驟

### 1. 開啟建立流動性並連線錢包

建立流動性：[https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

右上角確認網路為「主網」，點選「連線錢包」，建議使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2. 選擇基礎代幣與報價代幣

* **基礎代幣**：選擇你發行或要加池的代幣（連線錢包後從錢包代幣中選擇）；
* **報價代幣**：點選報價代幣下拉，選擇 SUI、USDC 或 USDT。

<figure><img src="../.gitbook/assets/sui-cetus-step2.png" alt="選擇代幣對"><figcaption><p>代幣對：基礎代幣與報價代幣</p></figcaption></figure>

### 3. 設定初始價格

「開盤價格」表示 1 個基礎代幣等於多少個報價代幣，例如填 `0.001` 表示 1 個基礎代幣定價 0.001 個報價代幣。

<figure><img src="../.gitbook/assets/sui-cetus-step3.png" alt="設定初始價格"><figcaption><p>開盤價格：1 個基礎代幣對應的報價代幣數量</p></figcaption></figure>

### 4. 填寫加池數量

填寫報價代幣數量，基礎代幣數量會按初始價格自動計算；也可以使用 20% / 50% / 80% / 100% 快捷比例。

<figure><img src="../.gitbook/assets/sui-cetus-step4.png" alt="填寫加池數量"><figcaption><p>加池數量：填寫報價代幣數量，基礎代幣自動計算</p></figcaption></figure>

### 5. 點選「建立」並簽名

核對代幣對、初始價格與數量，以及頁面顯示的「費用 1 SUI」，點選建立按鈕，在錢包中確認交易並支付建池費用。

<figure><img src="../.gitbook/assets/sui-cetus-step5.png" alt="建立與費用"><figcaption><p>核對費用 1 SUI，點選按鈕並在錢包簽名</p></figcaption></figure>

## 結果與注意事項

* 頁面顯示交易雜湊，且能在 Suiscan / Cetus 查到池子，即表示建池成功。
* 初始價格決定池子的開盤價，提交前請核對；建池後價格由池子交易決定。
* 需要兩種代幣都有足夠餘額，任一不足都會失敗。
* 平臺服務費為 **1 SUI / 筆**，Cetus 官方建池費用與網路 Gas 另付，以頁面提示為準。

## 常見問題

### Q: 建立的是哪種池子？

**A:** 本工具在 Cetus 上建立流動性池；頁面會顯示當前費用與支援的代幣對。

### Q: 初始價格怎麼填？

**A:** 填 1 個基礎代幣等於多少個報價代幣。例如 1 個基礎代幣定價 0.01 USDT，就填 0.01。

### Q: 建池失敗怎麼辦？

**A:** 常見原因是兩種代幣餘額不足、初始價格異常或網路擁堵；補齊餘額、檢查引數後重試。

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
