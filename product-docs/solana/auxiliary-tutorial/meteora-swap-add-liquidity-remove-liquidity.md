---
description: 在 Meteora 官方介面或 GTokenTool 建立 DLMM / DAMM 流動性並撤出的輔助教程。
---

# Meteora swap加池子/撤池子教程

Meteora 提供 Solana 上的流動性基礎設施（含動態池、DLMM 等）。建立池後，代幣有機會被 Jupiter 等聚合器路由（是否展示取決於 Jupiter 規則與池子質量）。

## 準備事項

1. Solana 錢包與足夠的目標代幣、報價代幣（SOL/USDC 等）。
2. 若希望更容易被聚合器收錄，需滿足對方對流動性規模等要求（以 Jupiter 文件為準）。
3. 也可直接用 GTokenTool CreatePool 選擇 **DLMM** 或 **DAMM V2**。

## 操作步驟

### 推薦：GTokenTool

開啟 [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)，選擇 **DLMM** 或 **DAMM V2**，按對應教程填寫。平臺費 **0.08 SOL / 池**。

### 官方介面（輔助）

1. 開啟 Meteora 應用：[https://app.meteora.ag](https://app.meteora.ag)（池型別入口以官網導航為準）。找到 Create Pool / 建立池：

<figure><img src="../../.gitbook/assets/image (405).png" alt=""><figcaption></figcaption></figure>

2. 選擇 Create Pool / 建立池，按專案選擇池型別（波動池 / 穩定池等；部分 meme 選項可能永久鎖流動性，請讀清說明）。

<figure><img src="../../.gitbook/assets/image (406).png" alt=""><figcaption></figcaption></figure>

3. 選擇 Base（你的代幣）與 Quote（SOL/USDC 等），輸入初始數量以確定價格。

<figure><img src="../../.gitbook/assets/image (407).png" alt=""><figcaption></figcaption></figure>

4. 錢包確認後進入池子頁，可用 Deposit / Withdraw / Swap 管理。

<figure><img src="../../.gitbook/assets/image (311).png" alt=""><figcaption></figcaption></figure>

### 撤池

在官方池子頁選 **Withdraw**，或用 GTokenTool [移除流動性](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)（DAMM V2 等需選對池型別）。

## 常見問題

### Q: 一定要滿 500 美元流動性嗎？

**A:** 那是舊文件對「更易上 Jupiter」的經驗門檻，不是鏈上硬性創池條件；以 Jupiter 最新上幣/路由要求為準。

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
