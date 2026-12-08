---
description: 按介面順序逐步演示在 Solana 上建立 NFT：連線錢包、上傳圖片、填寫資訊、設定許可權並確認。
icon: hexagon-vertical-nft
---

# 如何在 Solana 上創建 NFT

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "如何在 Solana 上創建 NFT" — id: kbrfPkLL7hYcTORB7mSx, path: /solana/chuang-jian-dai-bi/solana-mint-nft

***

### description: 按介面順序逐步演示在 Solana 上建立 NFT：連線錢包、上傳圖片、填寫資訊、設定許可權並確認。

## 如何在 Solana 上創建 NFT

本篇按建立頁面的順序，逐步說明如何用 GTokenTool 在 Solana 上建立一個 NFT：連線錢包、選擇 NFT 模式、上傳圖片、填寫資訊、設定許可權，最後確認建立。每一步都附有介面截圖，適合第一次操作的使用者對照使用。

這裡介紹的與 [Solana NFT建立教程](mint-nft.md) 是同一個功能，那篇附有影片演示。

### 準備事項

1. Solana 錢包（[幻影錢包Phantom安裝教程](https://docs.gtokentool.com/auxiliary-tutorial/phantom-wallet-installation)）。
2. 平臺服務費為 0.05 SOL。加上賬戶租金、網路費等雜項後，錢包實際要準備的會多於 0.05 SOL，具體以頁面提交前顯示為準。
3. 準備好翻牆軟體（VPN/加速器），保證網路通暢。
4. NFT 圖片（作為 Logo 上傳）和相關資訊。
5. 在手機上操作時，請使用 Phantom 錢包或歐易 Web3 錢包，不要使用 TP 錢包：TP 錢包無法上傳 Logo。

### 操作步驟

#### 1. 連線幻影錢包

開啟發幣頁面：[https://sol.gtokentool.com/zh-TW/Token/createToken](https://sol.gtokentool.com/zh-TW/Token/createToken)，點選“連線錢包”，並在網路節點中選擇 **Main**（主網）。下圖使用測試網演示，實際建立請選擇 Main。

<figure><img src="../../.gitbook/assets/01-connect.png" alt=""><figcaption><p>點選連線錢包並選擇網路</p></figcaption></figure>

點選“連線錢包”後會彈出錢包選擇視窗，選擇幻影錢包（Phantom）並在錢包中確認連線。錢包裡需要有足夠的 SOL，用於支付 0.05 SOL 服務費以及賬戶租金、網路費等雜項，具體金額以頁面提交前顯示為準。

<figure><img src="../../.gitbook/assets/02-form.png" alt=""><figcaption><p>選擇幻影錢包</p></figcaption></figure>

連線成功後，頁面右上角會顯示你的錢包地址。

<figure><img src="../../.gitbook/assets/tw-dytbdseDabQevKWQbAhv-Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>右上角顯示錢包地址</p></figcaption></figure>

#### 2. 選擇 NFT 模式

點選“代幣模式”下拉框，選擇“NFT”。頁面會切換為 NFT 的填寫項。

<figure><img src="../../.gitbook/assets/tw-zAlpw7rDpKRSm0iQdYdz-Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>選擇NFT模式</p></figcaption></figure>

#### 3. 上傳 NFT 圖片

點選 Logo 區域，選擇要作為 NFT 的圖片。頁面建議尺寸為 1000×1000 畫素，支援 png、jpg、gif 格式。如果圖片無法上傳，請切換網路後再試。上傳成功後，圖片和檔名會顯示在上傳區域中。

<figure><img src="../../.gitbook/assets/tw-wrMmMClitzUZ1pAs0Kh7-Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>上傳NFT圖片</p></figcaption></figure>

#### 4. 填寫 NFT 資訊

<figure><img src="../../.gitbook/assets/tw-y69TkTOGYnVhd6lrv95M-Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>填寫NFT資訊</p></figcaption></figure>

**NFT全稱**：NFT 的名稱，最多 32 個字元。

**NFT簡稱**：NFT 的簡稱，最多 10 個字元。

**NFT描述**：對這個 NFT 的介紹。

#### 5. 填寫選填資訊

以下內容都是選填，不需要的可以留空：

<figure><img src="../../.gitbook/assets/tw-vxx2lmk7SbG7gLA4c937-Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>填寫選填資訊</p></figcaption></figure>

**官網**：專案官網連結。

**電報**：Telegram 連結。

**推特**：Twitter（X）連結。

**Discord**：Discord 連結。

**標籤**：最多新增 5 個。輸入標籤內容後點選“新增”按鈕即可新增，不合適的標籤可以刪除。

#### 6. 設定高階選項（選填）

開啟“高階選項”開關後，可以決定建立時是否放棄以下許可權：

<figure><img src="../../.gitbook/assets/tw-dWrgCZsTwhsugUuSLrbl-Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>高階選項</p></figcaption></figure>

**放棄更新許可權**：放棄後將無法再修改 NFT 的後設資料（名稱、簡稱、圖片等）。

**放棄凍結許可權**：放棄後將無法凍結持有者錢包中的代幣。

#### 7. 點選“確定”，完成建立

核對所有資訊後，點選“確定”按鈕，並在彈出的錢包視窗中確認支付。建立成功後，頁面會彈出“建立代幣成功”視窗，顯示代幣合約地址，可以點選複製。

<figure><img src="../../.gitbook/assets/tw-4yzBgpgyzv6qlZgq9Ele-Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>建立成功，顯示合約地址</p></figcaption></figure>

### 結果與注意事項

* 彈窗顯示“建立代幣成功”和合約地址，即表示 NFT 已建立。可以在 Solana 區塊鏈瀏覽器 [https://solscan.io](https://solscan.io) 中搜尋該地址檢視。
* 放棄許可權後無法恢復，請在建立前想清楚。
* 錢包裡暫時不顯示圖片或名稱，通常是錢包資訊更新有延遲，可以先在區塊鏈瀏覽器中檢視。

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**

\</cursor\_untrusted\_data\_1337>
