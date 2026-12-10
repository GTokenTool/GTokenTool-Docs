---
description: 通過多個地址同步賣出 PancakeSwap V2 池子裡的代幣，每個地址單獨設定賣出數量，一次性打包進同一個區塊，避免單筆大額賣出砸盤。
---

# PancakeSwap V2一鍵賣出教程

**GTokenTool 一鍵賣出**支援 PancakeSwap V2 流動性池：匯入多個錢包後，每個錢包單獨填寫賣出數量，授權、賣出和服務費一起提交，儘量落在同一個區塊裡。

適合已經畢業到 PancakeSwap V2、或本來就在 V2 池子裡交易的代幣。還在 FOUR.MEME 內盤的代幣請用 [FOUR一鍵賣出教程](four-sell.md)；PancakeSwap V3 集中流動性池請用 [PancakeSwap V3一鍵賣出教程](pancakeswap-v3-sell.md)。

## 準備事項

1. 一臺電腦或者一部手機。
2. BSC 錢包（[小狐狸 MetaMask 錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 要賣出的代幣地址，以及它在 PancakeSwap V2 對應的底池幣（通常是 WBNB 或 USDT）。
4. 要賣出代幣的錢包私鑰，以及每個錢包預留的 BNB Gas。

## 操作步驟

### 1. 開啟頁面並確認網路

進入 `https://www.gtokentool.com/FourSell?chainId=56`，確認右上角網路是 **BNB Chain**。

這個頁面不需要連線錢包：後面的錢包通過匯入私鑰或直接生成來新增。

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>一鍵賣出頁面：右上角確認 BNB Chain</p></figcaption></figure>

### 2. 填寫代幣地址並選擇 SWAP(V2)

填入代幣合約地址，確認下方顯示的代幣名稱、簡稱和精度是否正確，然後在「DEX 選擇」裡點 **SWAP(V2)**。

<figure><img src="../.gitbook/assets/kunbang-v2-sell-01.png" alt=""><figcaption><p>選擇 SWAP(V2)，填寫代幣地址和底池幣</p></figcaption></figure>

### 3. 選擇底池幣

「選擇底池幣」預設 WBNB，也可以從下拉里選常用幣，或直接貼上底池幣合約地址。

底池幣選錯會導致讀不到池子：頁面會提示「報價讀不出來」。這時先確認這個代幣在 PancakeSwap V2 上到底和哪個幣組池（WBNB、USDT、BUSD 等），換成正確的底池幣即可。看到「SWAP(V2) 上已找到這個代幣的池子」說明路線可用。

### 4. 設定滑點

「滑點設定」預設 10%，按每個錢包實際賣出數量的報價打折，作為最低成交額。滑點太小容易失敗，太大則可能接受較差的價格。

### 5. 匯入或生成錢包

點「生成錢包」或「匯入錢包」開啟錢包管理：

* **生成錢包**：填數量後點「生成」，錢包會加密儲存在本機瀏覽器；生成後請立刻匯出私鑰備份。
* **匯入錢包**：每個私鑰一行貼上即可。

每個錢包至少保留 0.001 BNB 作為 Gas。

<figure><img src="../.gitbook/assets/kunbang-v2-sell-02.png" alt=""><figcaption><p>錢包管理：匯入私鑰或生成新錢包</p></figcaption></figure>

### 6. 逐行填寫賣出數量

在「賣出數量（代幣簡稱）」列裡為每個錢包填寫數量：

* 數量相同時，在「統一賣出數量」裡填一個數，點「應用到全部」；
* 想全部賣完，點該行「最大」；
* 每一行都要填，留空會點名提示。

<figure><img src="../.gitbook/assets/kunbang-v2-sell-03.png" alt=""><figcaption><p>三個錢包分別填寫賣出數量，服務費按階梯價彙總</p></figcaption></figure>

### 7. 點選「一鍵賣出」

點選後頁面會依次**取報價 → 取 nonce → 模擬整批交易 → 本地簽名 → 提交 bundle → 等待打包**。任何一筆模擬不過都會在簽名前停下，不花錢。

成功後「狀態」顯示 **已上鍊**，下方列出每個錢包的授權、賣出和第 1 個錢包支付的服務費，雜湊可點「區塊瀏覽器」檢視。

<figure><img src="../.gitbook/assets/kunbang-v2-sell-04.png" alt=""><figcaption><p>賣出成功：授權、賣出和服務費都已打包上鍊</p></figcaption></figure>

## 結果與注意事項

* 多地址同區塊賣出，降低單筆大額賣出對價格的衝擊；不保證賣在最高價。
* 服務費 0.008 BNB/地址（≤10 個），>10 個全部按 0.005 BNB/地址，由第 1 個錢包統一支付；每個錢包另留約 0.001 BNB Gas。
* 底池幣必須和代幣在 V2 的池子一致，否則讀不到報價；V2 是固定費率標準池。
* 模擬不通過時不上鍊、不扣服務費；先修正餘額、授權或報價問題。
* 私鑰只在本地簽名，使用專門的新錢包，賣完及時更換。

## 常見問題

### Q: V2 和 V3 怎麼選？

**A:** 看代幣的流動性在哪種池子裡。PancakeSwap V2 是固定費率的標準池，V3 是集中流動性池、按費率檔區分；頁面裡選錯 DEX 會讀不到報價。

### Q: 底池幣填什麼？

**A:** 填這個代幣在 V2 池子裡配對的另一個幣。最常見的是 WBNB，也有 USDT、BUSD 等；不確定時去 PancakeSwap 的代幣頁面看交易對。

### Q: 為什麼有授權交易？

**A:** 錢包之前沒把代幣授權給 V2 路由時，系統會先自動授權，再賣出；授權和賣出都會出現在結果列表裡。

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
