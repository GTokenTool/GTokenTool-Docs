---
description: Jito Bundle（捆綁包）如何讓多筆交易原子執行，以及在 GTokenTool 中的用途。
---

# Jito 捆綁包

## 什麼是 Jito Bundle？

Jito Bundle 把多筆交易打包，爭取按順序、**原子**執行：包內交易要麼按設計一起成功上鍊，要麼在失敗場景下避免「只成功一半」的暴露（具體以保證人/區塊構建結果為準）。

通俗例子：若「建立流動性 + 買入」打成一個捆綁包，可降低兩筆分開上鍊時被夾擊或中間插隊的風險。

## 和 GTokenTool 的關係

1. **給驗證者/構建者小費**：提高打包優先順序。
2. **多步策略**：發幣後的建池、買入、中轉等工具裡，若頁面提供 Jito 選項，可按提示開啟。
3. **不是萬能**：引數錯誤、餘額不足、賬戶許可權不對時，捆綁同樣會失敗；失敗時通常不收取平臺成功服務費，但仍可能有網路成本。

## 常見問題

### Q: 所有 GTokenTool 操作都走 Jito 嗎？

**A:** 否。僅部分工具/模式提供；看頁面是否出現捆綁小費或 Jito 相關開關。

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
