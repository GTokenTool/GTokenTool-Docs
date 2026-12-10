---
description: 在瀏覽器本地掃私鑰，生成尾號 8888 這類好記的普通 EVM 錢包。
---

# 靚號錢包

靚號錢包會不斷生成私鑰、推地址、比對，直到地址帶上字首或字尾（尾號 8888 最常見）就停下。生成的是一個普通 EVM 錢包，沒有額外許可權，可以直接匯入 MetaMask 使用。

## 準備事項

1. 一個 EVM 錢包工具頁面：[https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56)。
2. 想好的字首或字尾。十六進位制只有 `0-9` 和 `a-f`，例如 `8888`、`6666`、`abcd`。
3. 位數越多掃描越慢：3 位約幾秒，4 位約半分鐘，5 位可能要十幾分鍾。

## 操作步驟

### 1. 填字首或字尾

開啟頁面，在「字尾」裡填入要的字元；需要字首就填「字首（可選）」，不含 `0x`。

<figure><img src="../../.gitbook/assets/wallet-vanity-form.png" alt=""><figcaption><p>填寫字首 / 字尾後開始掃描</p></figcaption></figure>

### 2. 開始掃描

點 `開始掃描`，瀏覽器會在本機不停生成私鑰並比對地址。掃描期間可以讓它自己跑，不要關頁面。

### 3. 儲存地址和私鑰

命中的地址帶上字首/字尾時會停下，頁面顯示地址和私鑰。點 `複製私鑰` 或 `下載備份`，立刻離線儲存。

<figure><img src="../../.gitbook/assets/wallet-vanity-result.png" alt=""><figcaption><p>命中後顯示地址和私鑰</p></figcaption></figure>

## 結果與注意事項

* 靚號錢包是普通 EVM 錢包，沒有額外許可權；只是地址好記、好認。
* 私鑰只在本機生成，不上傳伺服器；但存在這臺裝置上就等於存在這臺裝置上。
* 不要發私鑰到聊天工具；公用電腦用完清理瀏覽器資料。
* 靚號一般用作機器人錢包或燃燒錢包，長期資金放大額硬體錢包。

## 常見問題

### Q: 靚號錢包安全嗎？

**A:** 私鑰在本機生成，和你自己生成的錢包一樣；匯出後離線儲存，當熱錢包用。

### Q: 4 位字尾要掃多久？

**A:** 看字元組合，可能幾秒到幾十分鐘。啟動後讓它自己掃，不要反覆重新整理。

### Q: 能當主錢包用嗎？

**A:** 可以，但靚號一般用於機器人錢包或小額錢包，長期資金建議放硬體錢包。

### Q: 能一次生成多個嗎？

**A:** 能，用「批次生成錢包」一次生成一批地址與私鑰。

## 連線 GTokenTool

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/GTokenTool/GTokenTool-Docs)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
