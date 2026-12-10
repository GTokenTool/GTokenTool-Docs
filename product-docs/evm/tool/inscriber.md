---
description: 把文本或十六進位制資料寫進交易 calldata，單錢包銘刻或多錢包批次。
---

# EVM 銘文銘刻：把字串寫進交易資料

銘刻不呼叫鑄造合約，而是把一段 UTF-8 文本或十六進位制資料原樣放進交易的 calldata，傳送給當前錢包自己、附帶 0 原生幣。交易成功只代表資料已經上鍊；銘文是否有效，由對應協議的 Indexer 判斷。

## 準備事項

1. 開啟銘刻工具：[https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56)，頂欄切到要落資料的網路。
2. 準備要寫入的內容：普通文本、BSC-20 風格的 JSON，或直接是十六進位制 calldata。單條上限 64 KB，內容越長約消耗越多 Gas。
3. 單錢包銘刻連線錢包即可；多錢包批次需要先用本機錢包保險箱匯入或生成錢包。費用只有鏈上 Gas，不收平臺服務費。

## 操作步驟

### 1. 選模板或直接輸入內容

「銘文資料」卡片右上角切換 `文本模式` / `十六進位制`，`銘文模板` 裡可選「通用文本 · Raw」「BSC-20 Mint 模板」「自定義 JSON」，點 `填入模板` 會寫進內容框，再按需改。輸入框下方即時顯示位元組數，例如 `59 bytes · 單條上限 64 KB`。

<figure><img src="../../.gitbook/assets/tool-ins-data.png" alt=""><figcaption><p>填入模板或手寫內容，下方顯示位元組數</p></figcaption></figure>

頁面按 UTF-8 原樣編碼，不改寫 JSON 順序，也不自動補字元——內容長什麼樣，上鍊就是什麼樣。

### 2. 核對交易預覽

右側「交易預覽」列出簽名前的全部關鍵資訊：傳送錢包、接收地址（當前錢包自己）、附帶金額 `0 BNB`、錢包餘額、預計 Gas 與 Gas 用量，以及最終 Calldata 和內容雜湊。

<figure><img src="../../.gitbook/assets/tool-ins-preview.png" alt=""><figcaption><p>簽名前核對最終 calldata 與預計 Gas</p></figcaption></figure>

點 Calldata 右上角的 `複製` 可以留一份存檔；內容雜湊要和你在別處核對的資料一致。

### 3. 按需展開進階設定

「進階設定」裡可以填 `Gas Price（Gwei）`（留空自動）、`Gas Limit`（留空自動估算）、`執行次數`（每個錢包 1–50 次）、最小 / 最大延遲（秒）；批次模式還能選 `併發錢包數`（1 到 5，預設 1 為順序執行）。

<figure><img src="../../.gitbook/assets/tool-ins-advanced.png" alt=""><figcaption><p>進階設定：Gas、執行次數、延遲與併發</p></figcaption></figure>

### 4. 檢查並銘刻

點 `檢查並銘刻`，彈出「確認銘文交易」視窗：錢包、鏈、接收地址、附帶金額、資料大小和將要寫入的完整資料都在這裡。核對無誤點 `簽名併發送`，在錢包裡確認。

<figure><img src="../../.gitbook/assets/tool-ins-confirm.png" alt=""><figcaption><p>確認視窗列出錢包、鏈、資料大小與完整內容</p></figcaption></figure>

## 結果與注意事項

* 交易確認後，資料就在這筆交易的 calldata 裡；「本地執行記錄」會記下雜湊和狀態，可以點 `複製記錄` 匯出核對。
* 銘刻成功不等於 Mint 成功。Ticker 是否首次出現、總量和持有人餘額，都要由對應協議的 Indexer 計算，頁面不冒充這個狀態。
* 同一錢包會先讀取 pending nonce，再按 nonce + 1 連續廣播，全部發完再統一等回執；同一瀏覽器裡另一個標籤頁正在銘刻時，頁面會攔住第二次執行。
* 多錢包批次用本機加密保險箱裡的錢包逐個簽名，私鑰不上傳；勾選「失敗後繼續執行其他錢包」可以跳過失敗的錢包繼續跑。
* 內容上鍊後改不了，提交前把 Calldata 和雜湊對一遍。

## 常見問題

### Q: 為什麼接收地址是「當前錢包自己」？

**A:** 這類銘文沒有鑄造合約，資料本身就是交易內容。發給自己的交易不帶轉賬，只把 calldata 寫進鏈上。

### Q: 銘刻要填合約地址嗎？

**A:** 不用。工具構造的是一筆普通 EVM 交易，所以只需要內容、錢包和網路。

### Q: 多錢包批次要一個個點錢包確認嗎？

**A:** 不用。批次模式用保險箱裡的錢包在本地簽名，按順序（或選擇的併發數）逐筆傳送；私鑰只在本地，不會上傳。

### Q: 一條銘文最大能寫多少？

**A:** 單條上限 64 KB。內容越大 calldata 越大，Gas 越高，超過上限會在輸入框下方直接提示。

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
