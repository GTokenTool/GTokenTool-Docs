---
description: 通過多個地址同步賣出 PancakeSwap V3 集中流動性池裡的代幣，每個地址單獨設定賣出數量，一次性打包進同一個區塊，避免單筆大額賣出砸盤。
---

# PancakeSwap V3一鍵賣出教程

**GTokenTool 一鍵賣出**支援 PancakeSwap V3 集中流動性池：匯入多個錢包後，每個錢包單獨填寫賣出數量，授權、賣出和服務費一起提交，儘量落在同一個區塊裡。

V3 和 V2 的區別是**同一個代幣對會有多個費率檔**（0.01%、0.05%、0.25%、1%），賣出時要選和實際池子一致的 Fee Tier，否則讀不到報價。還在 FOUR.MEME 內盤的代幣請用 [FOUR一鍵賣出教程](four-sell.md)；V2 標準池請用 [PancakeSwap V2一鍵賣出教程](pancakeswap-v2-sell.md)。

## 準備事項

1. 一臺電腦或者一部手機。
2. BSC 錢包（[小狐狸 MetaMask 錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 要賣出的代幣地址、對應的底池幣，以及代幣所在 V3 池子的費率檔。
4. 要賣出代幣的錢包私鑰，以及每個錢包預留的 BNB Gas。

## 操作步驟

### 1. 開啟頁面並確認網路

進入 `https://www.gtokentool.com/FourSell?chainId=56`，確認右上角網路是 **BNB Chain**。這個頁面不需要連線錢包。

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>一鍵賣出頁面：右上角確認 BNB Chain</p></figcaption></figure>

### 2. 填寫代幣地址，選擇 SWAP(V3)

填入代幣合約地址，確認代幣名稱、簡稱和精度；在「DEX 選擇」裡點 **SWAP(V3)**。

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>選擇 SWAP(V3)，選擇底池幣和 Fee Tier</p></figcaption></figure>

### 3. 選擇底池幣

「選擇底池幣」預設 WBNB，也可以從下拉里選常用幣，或直接貼上底池幣地址。

底池幣要和代幣實際所在的 V3 池子一致；選錯時頁面會提示讀不到報價。

### 4. 選擇 Fee Tier

在「Fee Tier」裡選池子的費率檔：**0.01% / 0.05% / 0.25% / 1%**。

同一個代幣對可能在不同費率檔都有池子，但流動性通常集中在其中一檔。選錯檔會讀不到報價；頁面看到「SWAP(V3) 上已找到這個代幣的池子」才說明路線可用。

不確定費率檔時，去 PancakeSwap 的代幣頁面看池子的手續費率。

### 5. 設定滑點

「滑點設定」預設 10%，按每個錢包實際賣出數量的報價打折，作為最低成交額。V3 集中流動性池的價格變化可能更快，薄池建議適當放寬，但不要為了成交把滑點拉到極高。

### 6. 匯入或生成錢包

點「生成錢包」或「匯入錢包」：

* **生成錢包**：填數量後點「生成」，錢包加密儲存在本機，生成後立刻匯出私鑰備份；
* **匯入錢包**：每個私鑰一行。

每個錢包至少保留 0.001 BNB 作為 Gas。

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>錢包管理：匯入私鑰或生成新錢包</p></figcaption></figure>

### 7. 逐行填寫賣出數量

在「賣出數量（代幣簡稱）」列裡為每個錢包填寫數量；數量相同可「應用到全部」，想全部賣完可點該行「最大」。每一行都要填。

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>三個錢包分別填寫賣出數量，服務費按階梯價彙總</p></figcaption></figure>

### 8. 點選「一鍵賣出」

點選後頁面依次**取報價 → 取 nonce → 模擬整批交易 → 本地簽名 → 提交 bundle → 等待打包**。模擬不過會在簽名前停下，不花錢。

成功後「狀態」顯示 **已上鍊**，下方列出每個錢包的授權、賣出和第 1 個錢包支付的服務費。

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>賣出成功：授權、賣出和服務費都已打包上鍊</p></figcaption></figure>

## 結果與注意事項

* 多地址同區塊賣出，降低單筆大額賣出對價格的衝擊；不保證賣在最高價。
* 服務費 0.008 BNB/地址（≤10 個），>10 個全部按 0.005 BNB/地址，由第 1 個錢包統一支付；每個錢包另留約 0.001 BNB Gas。
* V3 必須選對 Fee Tier（0.01% / 0.05% / 0.25% / 1%），選錯會讀不到報價。
* 模擬不通過時不上鍊、不扣服務費；薄池適當放寬滑點，但不要為了成交拉到極高。
* 私鑰只在本地簽名，使用專門的新錢包，賣完及時更換。

## 常見問題

### Q: Fee Tier 怎麼確定？

**A:** 去 PancakeSwap 開啟這個代幣的池子頁面，看它的手續費率（0.01%、0.05%、0.25% 或 1%），在頁面裡選同一檔。選錯檔通常表現為「報價讀不出來」。

### Q: V3 和 V2 怎麼選？

**A:** 看代幣的流動性在哪種池子裡。V3 是集中流動性池、按費率檔區分；V2 是固定費率的標準池。選錯 DEX 會讀不到報價。

### Q: 為什麼有授權交易？

**A:** 錢包之前沒把代幣授權給 V3 路由時，系統會先自動授權，再賣出；授權和賣出都會出現在結果列表裡。

### Q: 服務費怎麼算？

**A:** 10 個及以下地址 0.008 BNB/地址，超過 10 個全部按 0.005 BNB/地址，由第 1 個錢包統一支付；每個錢包另留約 0.001 BNB Gas。

### Q: 私鑰安全嗎？

**A:** 私鑰只在本地簽名，不上傳伺服器。建議使用專門的新錢包，賣完及時更換。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/GTokenTool/GTokenTool-Docs)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
