---
description: 一鍵賣出總覽：FOUR.MEME、PancakeSwap V2、PancakeSwap V3 怎麼選，費用與私鑰安全。
---

# 一鍵賣出（FOUR / V2 / V3）

一鍵賣出是同一個入口，DEX 可選 **FOUR.MEME 內盤**、**SWAP(V2)** 和 **SWAP(V3)**：匯入多個錢包後，每個錢包單獨填寫賣出數量，授權、賣出和服務費一起提交，儘量落在同一個區塊裡，避免單筆大額賣出砸盤。

選哪一檔，取決於代幣現在的流動性在哪裡。具體步驟按 DEX 分開寫在下面三篇裡：

* [FOUR 一鍵賣出教程](../kun-bang-zhuan-qu/four-sell.md)：代幣還在 FOUR.MEME 內盤。
* [PancakeSwap V2 一鍵賣出教程](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md)：代幣在 V2 標準池。
* [PancakeSwap V3 一鍵賣出教程](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md)：代幣在 V3 集中流動性池，需要選 Fee Tier。

## 準備事項

1. 一臺電腦或者一部手機。
2. BSC 錢包（[小狐狸 MetaMask 安裝教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 要賣出的代幣地址，以及它所在的 DEX：FOUR、V2 或 V3。
4. V2/V3 需要確認底池幣；V3 還要確認費率檔（0.01% / 0.05% / 0.25% / 1%）。
5. 要賣出代幣的錢包私鑰，以及每個錢包預留約 0.001 BNB Gas。
6. 服務費：10 個及以下地址 0.008 BNB/地址，超過 10 個全部按 0.005 BNB/地址，由第 1 個錢包統一支付。

## 操作步驟

### 1. 先確認代幣在哪個池子

* 還在 FOUR.MEME 內盤：用 FOUR 一鍵賣出。
* 已經畢業到 PancakeSwap V2：用 SWAP(V2)。
* 在 V3 集中流動性池：用 SWAP(V3)，並確認 Fee Tier。

選錯 DEX 會讀不到報價。

### 2. 開啟一鍵賣出頁面，選擇 DEX

開啟 [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56)，確認右上角網路是 **BNB Chain**。頁面不需要連線錢包。

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>一鍵賣出頁面：右上角確認 BNB Chain</p></figcaption></figure>

在「DEX 選擇」裡點對應檔位：FOUR.MEME、SWAP(V2) 或 SWAP(V3)。

### 3. 填寫代幣、底池幣與滑點

* 填代幣合約地址，確認名稱、簡稱和精度。
* V2/V3 選擇底池幣；V3 再選 Fee Tier。
* 設定滑點：按每個錢包實際賣出數量的報價打折，作為最低成交額。滑點太小容易失敗，太大可能接受較差價格。

### 4. 匯入或生成錢包

點「生成錢包」或「匯入錢包」：

* **生成錢包**：填數量後生成，錢包加密儲存在本機瀏覽器；生成後立刻匯出私鑰備份。
* **匯入錢包**：每個私鑰一行貼上。

每個錢包至少保留 0.001 BNB 作為 Gas。

### 5. 逐行填寫賣出數量

在「賣出數量」列裡為每個錢包填寫數量：

* 數量相同：在「統一賣出數量」裡填一個數，點「應用到全部」。
* 全部賣完：點該行「最大」。
* 每一行都要填，留空會點名提示。

### 6. 點選「一鍵賣出」

頁面會依次取報價 → 取 nonce → 模擬整批交易 → 本地簽名 → 提交 bundle → 等待打包。任一筆模擬不過都會在簽名前停下，不花錢。

成功後狀態顯示 **已上鍊**，下方列出每個錢包的授權、賣出和服務費，雜湊可點「區塊瀏覽器」檢視。

## 結果與注意事項

* 多地址同區塊賣出，降低單筆大額賣出對價格的衝擊；這是降低衝擊，不保證賣在最高價。
* 服務費按地址階梯收，由第 1 個錢包統一支付；每個錢包另留 Gas。
* 私鑰只在本地簽名，不上傳伺服器；請使用專門的新錢包，賣完及時更換。
* 模擬不通過時不會上鍊、不扣服務費；先按頁面提示修正餘額、授權或報價問題。
* 最多支援 46 個錢包；頁面支援主網和測試網，正式操作以主網為準。

## 常見問題

### Q: FOUR、V2、V3 怎麼選？

**A:** 看代幣的流動性在哪裡：還在 FOUR 內盤選 FOUR；已畢業到 PancakeSwap V2 選 SWAP(V2)；V3 集中流動性池選 SWAP(V3)。

### Q: V3 的 Fee Tier 怎麼確定？

**A:** 去 PancakeSwap 開啟這個代幣的池子，看手續費率（0.01% / 0.05% / 0.25% / 1%），在頁面裡選同一檔。選錯通常表現為「報價讀不出來」。

### Q: 服務費怎麼算？

**A:** 10 個及以下地址 0.008 BNB/地址，超過 10 個全部按 0.005 BNB/地址，由第 1 個錢包統一支付；每個錢包另留約 0.001 BNB Gas。

### Q: 私鑰安全嗎？

**A:** 私鑰只在本地簽名，不上傳伺服器。建議使用專門的新錢包，賣完及時更換。

### Q: 為什麼有授權交易？

**A:** 錢包之前沒把代幣授權給對應路由時，系統會先自動授權，再賣出；授權和賣出都會出現在結果列表裡。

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
