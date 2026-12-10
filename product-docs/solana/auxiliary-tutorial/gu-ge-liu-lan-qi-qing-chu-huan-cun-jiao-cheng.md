---
description: 清除 Chrome 中單個網站的站點資料，排查 GTokenTool 或錢包擴充套件的快取異常。
---

# 谷歌瀏覽器清除快取教程

頁面空白、舊 UI、連線錢包異常時，可先清除 **sol.gtokentool.com**（或對應站點）的網站資料，再硬重新整理。無需清空瀏覽器全部歷史。

## 準備事項

1. 使用 Google Chrome（Edge 步驟類似）。
2. 確認要清理的站點域名（例如 `sol.gtokentool.com`）。
3. 清理前如有未儲存的表單內容先備份；擴充套件錢包本身資料通常不受「單個網站資料」清理影響，但請先確認錢包已備份。

## 操作步驟

### 1. 開啟設定 → 隱私和安全

Chrome 選單 → **設定** → **隱私和安全**。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. 進入網站設定 / Cookie

開啟 **網站設定**（或「Cookie 及網站資料」）。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-29-29.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. 檢視各網站的許可權及資料

進入「檢視各網站的許可權和儲存在您裝置上的資料」列表。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-30-53.png" alt=""><figcaption></figcaption></figure>

### 4. 搜尋並刪除目標網站

搜尋 `gtokentool` 或具體域名 → 開啟該站點 → **刪除資料** / 清除。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-32-31.png" alt=""><figcaption></figcaption></figure>

### 5. 回到站點硬重新整理

重新開啟 GTokenTool，使用 `Ctrl+Shift+R`（macOS：`Cmd+Shift+R`）強制重新整理，再連線錢包重試。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-34-53.png" alt=""><figcaption></figcaption></figure>

## 結果與注意事項

* 也可在位址列鎖頭圖示 → 網站設定 → 清除資料，路徑因 Chrome 版本略有差異。
* 若問題出在錢包擴充套件，到 `chrome://extensions` 確認 Phantom 已啟用且為官方擴充套件；必要時僅重置該站點授權，不要隨便「重置錢包」。

## 常見問題

### Q: 清快取會丟掉助記詞嗎？

**A:** 清除網站 Cookie/本地儲存一般不會刪除 Phantom 擴充套件內的錢包；助記詞仍以你的離線備份為準。若曾用瀏覽器同步，請另行評估同步風險。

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
