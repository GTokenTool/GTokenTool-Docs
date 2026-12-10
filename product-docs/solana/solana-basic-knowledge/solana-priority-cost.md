---
description: Solana 優先順序費用如何影響上鍊速度，以及 GTokenTool 中的檔位概念。
---

# Solana 優先順序費用

優先順序費用是你付給驗證者、用於**提高交易打包優先順序**的額外 SOL。網路擁堵時，提高優先費往往能降低長時間 pending 的機率。

## 要點

* 類似其他鏈裡「給礦工/驗證者的小費」，但模型與 Ethereum Gas 拍賣不同。
* GTokenTool 部分工具會提供優先費檔位或 Jito 小費選項；具體上限與預設值以**當前頁面**為準。
* 舊文件曾給出示意：較低檔單筆優先費可低至約 **0.00015 SOL** 量級，較高檔可能到約 **0.003 SOL** 量級——僅作數量級參考，請以提交前報價為準。

## 操作建議

1. 平常網路用預設檔即可。
2. 搶開盤、捆綁買入等場景再提高小費/優先費。
3. 優先費打得再高，指令本身失敗仍會失敗；先保證引數正確。

## 常見問題

### Q: 優先費和服務費是一回事嗎？

**A:** 不是。服務費是平臺收費；優先費/Jito 小費是給網路或區塊構建相關方的加速費用。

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
