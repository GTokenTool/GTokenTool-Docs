---
description: 在 Solana 上建立 NFT：選擇 NFT 模式，上傳圖片、填寫名稱與描述，並設定許可權。
icon: hexagon
---

# Solana NFT 創建教學

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana NFT 創建教學" — id: wDf6IcniC1YzlL5YKXH9, path: /solana/chuang-jian-dai-bi/mint-nft

***

### description: 在 Solana 上建立 NFT：選擇 NFT 模式，上傳圖片、填寫名稱與描述，並設定許可權。

## Solana NFT 創建教學

GTokenTool 的 NFT 建立功能用於在 Solana 上鑄造 NFT（非同質化代幣）：上傳圖片，填寫名稱、簡稱和描述，確認後即可生成一個鏈上唯一的數字藏品。工具符合 Metaplex 官方標準，不需要了解協議細節或編寫程式碼。

適合數字藝術家釋出作品、專案方製作 NFT 門票或會員卡，以及普通使用者鑄造自己的鏈上紀念品。如需按介面逐步截圖的版本，可參考 [如何在Solana上建立NFT](solana-mint-nft.md)。

### 影片教程

{% embed url="https://youtu.be/6ZC8B5t1Qb8?si=qwP-sdUb3izH-Psy" %}

### 準備事項

1. Solana 錢包（[幻影錢包Phantom安裝教程](https://docs.gtokentool.com/auxiliary-tutorial/phantom-wallet-installation)）。
2. 平臺服務費為 0.05 SOL。加上賬戶租金、網路費等雜項後，錢包實際要準備的會多於 0.05 SOL，可能需要約 0.07 SOL，具體以頁面提交前顯示為準。
3. 準備好翻牆軟體（VPN/加速器），保證網路通暢。
4. NFT 圖片（作為 Logo 上傳）和相關資訊。
5. 在手機上操作時，請使用 Phantom 錢包或歐易 Web3 錢包，不要使用 TP 錢包：TP 錢包無法上傳 Logo。

### 操作步驟

#### 1. 連線幻影錢包

開啟發幣頁面：[https://sol.gtokentool.com/zh-TW/Token/createToken](https://sol.gtokentool.com/zh-TW/Token/createToken)

點選“連線錢包”，在錢包中確認連線，並在網路節點中選擇 **Main**（主網）。下圖使用測試網演示，實際建立請選擇 Main。

<figure><img src="../../.gitbook/assets/01-connect.png" alt=""><figcaption><p>連線錢包並選擇主網</p></figcaption></figure>

#### 2. 選擇 NFT 模式，填寫 NFT 資訊

在“代幣模式”中選擇“NFT”，頁面會切換為 NFT 的填寫項。上傳 NFT 圖片後，填寫以下資訊：

<figure><img src="../../.gitbook/assets/02-form.png" alt=""><figcaption><p>選擇NFT模式</p></figcaption></figure>

**NFT全稱**：NFT 的名稱，最多 32 個字元。

**NFT簡稱**：NFT 的簡稱，最多 10 個字元。

**NFT描述**：對這個 NFT 的介紹。

#### 3. 新增聯絡方式（選填）

如需展示專案的社交連結，開啟“`新增聯絡方式`”開關，填寫需要的專案即可。

<figure><img src="../../.gitbook/assets/03-contacts.png" alt=""><figcaption><p>新增聯絡方式</p></figcaption></figure>

**官網**：專案官網連結。

**電報**：Telegram 連結。

**推特**：Twitter（X）連結。

**Discord**：Discord 連結。

#### 4. 設定高階選項（選填）

開啟高階選項後，可以決定建立時是否放棄以下許可權：

<figure><img src="../../.gitbook/assets/tw-KHVI0amaCQzNUGxZ2mkB-image.png" alt=""><figcaption><p>許可權設定</p></figcaption></figure>

* **放棄更新許可權**：放棄後將無法再修改 NFT 的後設資料（名稱、簡稱、圖片等）。
* **放棄凍結許可權**：放棄後將無法凍結持有者錢包中的代幣。
* **放棄增發許可權**：放棄後將無法再鑄造更多供應量。

#### 5. 點選“Confirm”，建立 NFT

核對所有資訊後，點選“`Confirm`”按鈕。錢包會彈出交易確認，在錢包中點選“`Confirm`”支付費用，即可完成建立。

<figure><img src="../../.gitbook/assets/tw-ElTi4356IxvzUovvS249-image.png" alt=""><figcaption><p>錢包確認</p></figcaption></figure>

#### 6. 檢視 NFT 資訊

建立成功後，頁面會顯示 NFT 的代幣合約地址，可以點選複製。

<figure><img src="../../.gitbook/assets/tw-ubjkiOSBlGPAuuEFItQe-image.png" alt=""><figcaption><p>合約地址顯示</p></figcaption></figure>

之後可以進入“`管理代幣`”，在 NFT 列表中找到剛建立的 NFT 進行後續管理；也可以在頁面上方的搜尋框中輸入合約地址直接查詢。你還可以在 Solana 區塊鏈瀏覽器 [https://solscan.io](https://solscan.io) 中搜尋地址檢視資訊。

<figure><img src="../../.gitbook/assets/tw-rYQnv3JExFf8ZmYqF7qk-Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>區塊鏈瀏覽器代幣資訊顯示</p></figcaption></figure>

### 結果與注意事項

* 頁面顯示合約地址、並能在“管理代幣”的 NFT 列表或 Solscan 中找到它，即表示建立完成。
* 放棄許可權後無法恢復，請在建立前想清楚。

### 常見問題

#### Q: Solana 上建立 NFT 需要合約開源嗎？

**A:** 不需要。Solana 上的代幣是透過官方已釋出的合約建立出來的賬戶，所有 SPL 代幣用的都是同一個合約。

#### Q: 為什麼建立之後錢包顯示未知代幣，或不顯示圖片？

**A:** Phantom 錢包的資訊有時會延遲，需要一段時間才能顯示 Logo 和名稱。可以先在 Solana 瀏覽器中搜尋合約地址檢視。

#### Q: 上傳圖片需要收費嗎？

**A:** 不需要。平臺使用 IPFS 儲存，上傳免費。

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
