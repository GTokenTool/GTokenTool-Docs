---
description: 在 Four.meme 建立代幣的同時，用多個錢包在同一區塊完成首買。支援上傳 Logo、自定義稅收和每個錢包單獨設定買入金額。
---

# FOUR建立代幣並捆綁買入教程

**GTokenTool Four 專區**把「建立 Four.meme 代幣」和「多個錢包首買」編成一批交易：建立那筆和各錢包的買入會盡量落在同一個區塊裡，減少建幣與首買之間的搶跑視窗。

整個過程**不需要連線瀏覽器錢包**，付款和建立都由你在頁面裡匯入或生成的錢包完成，私鑰只在本地簽名。

## 影片教程

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## 準備事項

1. 一臺電腦或者一部手機。
2. BSC 錢包（[小狐狸 MetaMask 錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 多個**全新的**錢包地址：至少 1 個（負責建立和付款）；想讓多個錢包參與首買就準備多個。
4. 第 1 個錢包準備足夠的 BNB：服務費 + 建立費用 + Gas；其餘錢包各自預留約 0.001 BNB Gas。
5. 每個錢包的買入金額（BNB 或所選底池幣）。

{% hint style="info" %}
本文截圖中的代幣名稱、地址和餘額僅作演示，操作時請換成你自己的代幣和錢包。
{% endhint %}

## 操作步驟

### 1. 開啟 Four 專區並確認網路

進入 `https://www.gtokentool.com/bundle`，確認右上角網路是 **BNB Chain**。

Four 專區只在 BNB Chain 主網可用；頁面頂部如果出現「僅 BNB Chain」的提示，先切換網路。

<figure><img src="../.gitbook/assets/kunbang-four-create-01.png" alt=""><figcaption><p>Four 專區：建立 Four.meme 代幣並用多個錢包同區塊首買</p></figcaption></figure>

### 2. 填寫代幣資訊並上傳 Logo

在「代幣資訊」裡填寫：

* **Logo URL**：貼上在 Four.meme 上傳後拿到的 `static.four.meme` 圖片連結，見 [FOURMEME 上傳 Logo 教程](fourmeme-upload-logo.md)。支援 JPG / PNG / GIF / SVG，建議圖片不超過 1 MB。
* **代幣名稱**：例如 `Four 專區演示幣`。
* **代幣簡稱**：例如 `FOURDEMO`。
* **描述**：一句話介紹這個幣。
* **官網 / X / Telegram**：選填，填了會寫進建立引數。

<figure><img src="../.gitbook/assets/kunbang-four-create-02.png" alt=""><figcaption><p>填寫代幣資訊、上傳 Logo，社交連結選填</p></figcaption></figure>

### 3. 選擇底池幣

「底池幣」預設 **BNB**，直接用 BNB 買入；也可以從下拉里選 USDT、USD1、BUSD、U、DOGE、FIST，或直接貼上代幣合約地址。

右側會顯示這個底池的募捐總額、首檔金額和價格階梯；不同底池的引數不同，以頁面顯示為準。

<figure><img src="../.gitbook/assets/kunbang-four-create-03.png" alt=""><figcaption><p>選擇底池幣，右側顯示募捐總額和價格階梯</p></figcaption></figure>

### 4. 設定稅率（選填）

不啟用稅收就是標準代幣，買賣不扣稅。需要含稅代幣時勾選「啟用稅收」，然後填寫：

* **買入稅率 / 賣出稅率**：1%–10%。
* **稅的去向**：錢包（營銷/捐贈）、銷燬、分紅、迴流（加流動性）四項，**合計必須等於 100%**。
* **錢包分成接收地址**：錢包分成不為 0 時必填。
* **最小分紅持倉**：持有超過這個數量才能拿分紅，最低 10000 枚。

頁面會即時顯示「當前合計 x%」，只有等於 100% 才能提交。

<figure><img src="../.gitbook/assets/kunbang-four-create-04.png" alt=""><figcaption><p>啟用稅收後，四項分配合計必須 100%</p></figcaption></figure>

### 5. 匯入或生成錢包

在「批次錢包」裡點「生成錢包」或「匯入錢包」：

* **生成錢包**：填數量後點「生成」，錢包會加密儲存在本機瀏覽器；生成後請立刻匯出私鑰備份。
* **匯入錢包**：每個私鑰一行貼上。

注意事項：

* 所有錢包請使用**全新地址**；
* 第 1 個錢包負責建立和支付全部服務費，餘額要充足；
* 每個錢包預留約 0.001 BNB 作為買入 Gas；
* 私鑰只在本地簽名，不上傳、不落盤；用完建議更換錢包。

<figure><img src="../.gitbook/assets/kunbang-four-create-05a.png" alt=""><figcaption><p>錢包管理：匯入私鑰或直接生成新錢包</p></figcaption></figure>

### 6. 設定每個錢包的買入金額

在表格的「買入金額（BNB）」列裡逐行填寫。數量相同可以用「統一買入金額」+「應用到全部」；想按餘額買滿點該行「最大」。

頁面會彙總「買入合計」和服務費。以 3 個錢包為例，將發 **5 筆**：建立 + 服務費 + 3 筆買入。

<figure><img src="../.gitbook/assets/kunbang-four-create-05.png" alt=""><figcaption><p>生成 3 個錢包，逐行填寫買入金額</p></figcaption></figure>

### 7. 點選「建立並首買」

確認服務費和買入合計無誤後，點「建立並首買」。頁面會依次執行：

1. 簽名登入 Four 介面；
2. 上傳 Logo（如果選的是本地圖片）；
3. 準備建立引數；
4. 計算這次建立會生成的代幣地址；
5. 整束模擬：任一筆不通過就停下，不花錢；
6. 本地簽名並提交交易。

成功後下方會顯示這次建立的**代幣合約地址**，可以直接複製，也可以點「去市值機器人」帶著這個地址繼續操作。

<figure><img src="../.gitbook/assets/kunbang-four-create-06.png" alt=""><figcaption><p>確認服務費和買入合計，點選建立並首買</p></figcaption></figure>

<figure><img src="../.gitbook/assets/kunbang-four-create-07.png" alt=""><figcaption><p>建立成功：顯示代幣地址和已完成步驟</p></figcaption></figure>

## 結果與注意事項

* 建立、服務費和各錢包首買儘量落在同一個區塊；通常 1–2 分鐘確認，但不保證買到最低價。
* 服務費按地址階梯收：≤10 個 0.03 BNB/地址，>10 個 0.005 BNB/地址，由第 1 個錢包統一支付；建立費、買入金額和各錢包 Gas 另計。
* 整束模擬任一筆不通過就停下、不花錢；成功後儲存頁面顯示的子幣合約地址。
* 含稅代幣的稅收四項分配合計必須 100%，建立後很難再改，提交前再核對。
* 私鑰只在本地簽名，使用全新錢包，建立完成後及時更換。

## 常見問題

### Q: 這個功能怎麼收費？

**A:** 階梯收費：10 個及以下地址 **0.03 BNB/地址**，超過 10 個全部按 **0.005 BNB/地址**，由第 1 個錢包統一支付。建立費用、買入金額和各錢包 Gas 另計。

### Q: 需要準備多少 BNB？

**A:** 第 1 個錢包要覆蓋「全部服務費 + 建立費用 + 自己的買入金額 + Gas」，其餘錢包各自準備「買入金額 + 約 0.001 BNB Gas」。頁面上的「服務費合計」和「買入合計」可以直接核對。

### Q: 為什麼提示「模擬失敗」？

**A:** 常見原因是某個錢包 BNB 不夠、底池幣餘額不夠，或稅收分配不等於 100%。頁面會指出是第幾筆沒過；按提示補齊後重試，模擬階段不會花錢。

### Q: 建立成功後在哪裡看代幣？

**A:** 頁面會顯示代幣合約地址，可複製到 Four.meme 或區塊瀏覽器檢視。Four.meme 的聯合曲線達到 100% 後會遷移到 PancakeSwap，具體規則以 Four.meme 官方為準。

### Q: 標準代幣和含稅代幣怎麼選？

**A:** 不需要交易稅就保持「啟用稅收」不勾選；需要營銷、分紅、銷燬或迴流機制時再啟用。稅收分配四項合計必須是 100%。

### Q: 私鑰安全嗎？

**A:** 私鑰只在瀏覽器本地簽名，不會上傳伺服器。請使用專門的新錢包，建立完成後及時更換，不要在長期存放資產的錢包上操作。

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
