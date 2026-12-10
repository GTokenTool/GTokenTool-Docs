---
description: 在 Orca 官方或 GTokenTool 建立/撤除流動性的輔助說明。
---

# Orca建立/撤除流動性(加池子)教程

Orca 是 Solana 上的主流 DEX 之一。你可以在 Orca 官方 UI 加池，也可以在 GTokenTool [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) 選擇 **Orca**。

## 準備事項

1. Solana 錢包；預留平臺費（GTokenTool **0.08 SOL / 池**）與 Orca 側賬戶/網路費。
2. 目標代幣與報價代幣餘額；瞭解穩定池/集中流動性引數含義。

## 操作步驟

### 推薦：GTokenTool

1. 開啟 [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)。
2. 選擇 **Orca**。
3. 按頁面填寫初始價格與存入數量 → 簽名。詳見 [Orca 建立池教程](../liquidity-management/orca-create-stable-liquidity.md)。

### 官方介面（輔助）

1. 開啟 [https://www.orca.so](https://www.orca.so) 流動性/池相關入口（舊文件常見 `orca.so/create-pool`），連線錢包。填寫代幣資訊：

<figure><img src="../../.gitbook/assets/image.avif" alt=""><figcaption></figcaption></figure>

2. 選擇代幣對與池型別，輸入數量或價格區間。

<figure><img src="../../.gitbook/assets/image (1).jpg" alt=""><figcaption></figcaption></figure>

3. 確認交易；儲存倉位資訊。可在流動性 / Portfolio 檢視：

<figure><img src="../../.gitbook/assets/image (312).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (313).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (314).png" alt=""><figcaption></figcaption></figure>

4. 撤出時在倉位頁減少流動性或關閉倉位，並以錢包確認為準。

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## 常見問題

### Q: 和 Raydium 池能共用嗎？

**A:** 不能。不同 DEX 的倉位互不通用，移除時必須選對平臺。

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
