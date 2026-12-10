---
description: 先在 Four.meme 等可公開訪問的地方上傳 Logo，拿到 static 連結，再填入 GTokenTool Four 專區。
---

# FOURMEME 上傳 Logo 教程

GTokenTool 的 Four 專區不儲存圖片。Logo 需要先在 Four.meme（或其它可公開訪問的圖床）上傳，拿到 `https://static.four.meme/...` 這類圖片連結，再把連結填到 Four 專區的 Logo URL。

## 準備事項

1. 一張 Logo 圖片：JPG / PNG / GIF / SVG，建議不超過 1 MB。
2. 一個能開啟 Four.meme 建立頁的瀏覽器。
3. BSC 錢包（[小狐狸 MetaMask 安裝教程](../fu-zhu-xin-xi/metamask-installation.md)）。
4. GTokenTool Four 專區：[https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle)。

## 操作步驟

### 1. 在 Four.meme 上傳圖片，複製 static 連結

開啟 Four.meme 建立頁並上傳 Logo，然後按 F12 開啟瀏覽器開發者工具，切到 Network（網路）面板，篩選 `static.four.meme`，複製上傳後返回的圖片地址。

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>在 Four.meme 上傳圖片後，從 Network 面板找 static.four.meme 連結</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>複製圖片連結</p></figcaption></figure>

Four.meme 頁面可能改版；只要拿到一個能在無痕視窗直接開啟的圖片連結即可。

### 2. 把連結貼上到 Four 專區並繼續建立

開啟 [Four 專區](https://www.gtokentool.com/bundle)，在「代幣資訊 → Logo URL」裡把連結貼上到「貼上圖片連結」框。

確認左側預覽圖正常顯示後，填寫代幣名稱、簡稱和描述，再按 [FOUR 建立代幣並捆綁買入教程](four-create-and-buy.md) 完成建立。

<figure><img src="../.gitbook/assets/kunbang-logo-04.png" alt=""><figcaption><p>把 static.four.meme 圖片連結貼上到 Four 專區的 Logo URL</p></figcaption></figure>

## 結果與注意事項

* 圖片存在 Four.meme 或你選的圖床，不經過 GTokenTool；GTokenTool 只把連結帶進建立引數。
* 連結必須是公開可訪問的 `https://` 地址；`blob:`、本地檔案路徑或需要登入的連結都不行。
* `static.four.meme` 的連結最穩；用其它圖床時先確認無痕視窗能直接開啟。
* 圖片建議不超過 1 MB，格式支援 JPG / PNG / GIF / SVG。
* 提交前再核對一次預覽；建立後修改 Logo 可能受 Four.meme 規則限制。

## 常見問題

### Q: 在哪裡上傳 Logo？

**A:** 在 Four.meme 建立頁上傳，按本文第 1 步拿到 `static.four.meme` 連結；也可以在其它公開圖床上傳，拿到能直接開啟的圖片連結。

### Q: 連結是什麼格式？

**A:** 推薦 `https://static.four.meme/...`；其它 `https://` 圖片連結也可以，但必須公開可訪問。

### Q: 貼上連結後預覽不顯示？

**A:** 先確認連結能在無痕視窗直接開啟、不是 `blob:` 或本地路徑；打不開就重新上傳再複製連結。

### Q: 圖片多大合適？

**A:** 建議不超過 1 MB，正方形圖片顯示效果最好；格式支援 JPG / PNG / GIF / SVG。

### Q: 建立後還能換 Logo 嗎？

**A:** 要看 Four.meme 的規則和代幣合約是否允許更新後設資料。提交前先確認預覽，避免建立後再改。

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
