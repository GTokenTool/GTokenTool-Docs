---
description: 在瀏覽器本地批次生成 TON V4R2 錢包地址和私鑰，並匯出 Excel。
---

# TON批次建立錢包教程

批次建立錢包工具用於一次生成多個 TON 錢包地址和私鑰：填寫數量、點「生成錢包」，金鑰對在瀏覽器本地建立，生成過程顯示即時進度，可隨時停止，結果可整份匯出 Excel。適合在批次傳送、批次歸集前準備小號錢包。

生成數量沒有 500 上限；再次生成會用新一批替換當前表格，不會累加。新錢包初始餘額為 0 TON，需要先轉入 TON 才能發起交易。

## 準備事項

1. 建議先斷開網路，再生成錢包，降低私鑰在聯網環境暴露的風險。
2. 確定要生成的數量；沒有固定上限，建議先小批次試跑，幾千個可以分多輪生成並分別匯出。
3. 準備一個離線儲存位置（U 盤、離線電腦等），匯出的 Excel 是明文。
4. 明白匯出檔案就等於錢包控制權：誰拿到檔案，誰就能動用這些地址裡的資產。

## 操作步驟

### 1. 開啟批次建立錢包頁

開啟頁面：[https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

頁面不需要連線錢包，填數量即可生成。

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="錢包生成器"><figcaption><p>錢包生成器入口</p></figcaption></figure>

### 2. 填寫生成數量

在「輸入數量」裡填要生成的錢包個數。沒有 500 上限；數量越大生成時間越長。

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="輸入生成數量"><figcaption><p>在輸入框填數量（紅框）</p></figcaption></figure>

### 3. 點選生成錢包

點「生成錢包」後，頁面會顯示「生成中 x / 總數」和進度條，表格每 25 個更新一次。生成過程中可以隨時點「停止」，已經生成的錢包會保留。

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="生成進度"><figcaption><p>紅框：進度和「停止」按鈕；下方是已生成的錢包</p></figcaption></figure>

生成完成後，表格會列出每個錢包的地址和私鑰（助記詞），下一步匯出 Excel。

### 4. 匯出 Excel 並離線儲存

點「匯出 Excel」，把當前生成的錢包整份匯出。匯出檔案包含地址和私鑰，屬於明文敏感資訊，請儲存到離線位置，不要放在網盤、聊天記錄或公開倉庫裡。

如果準備生成下一批，先匯出當前這批；新一批會替換當前表格，不會累加。

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="匯出 Excel"><figcaption><p>紅框：生成完成後點「匯出 Excel」</p></figcaption></figure>

## 結果與注意事項

* 表格裡出現地址和私鑰，並且能匯出 Excel，即表示生成完成。
* 數量沒有固定上限；再次生成會替換當前表格，不會累加。數量大時建議分多輪，每輪先匯出 Excel。
* 私鑰只在本地生成和儲存，頁面不會上傳；但仍建議斷網生成，並在離線裝置上儲存匯出檔案。
* 新錢包裡沒有 TON，也沒有鏈上賬戶；需要先轉入 TON 才能傳送交易或歸集資產。

## 常見問題

### Q: 生成的錢包真的歸我嗎？

**A:** 是。私鑰在瀏覽器本地生成，誰持有私鑰誰就控制錢包；平臺不儲存你的私鑰。

### Q: 匯出檔案丟了能找回嗎？

**A:** 不能。匯出檔案是恢復這些錢包的唯一憑證，丟失後無法找回，請離線備份。

### Q: 一次能生成多少個？

**A:** 沒有 500 上限；實際能生成多少取決於瀏覽器和裝置。建議先小批次試跑，幾千個可以分多輪生成並分別匯出 Excel。

### Q: 新錢包裡有餘額嗎？

**A:** 沒有。新錢包初始為 0 TON，需要先從其他錢包轉入 TON 才能發起交易。

### Q: 私鑰會被上傳到伺服器嗎？

**A:** 不會。生成過程在瀏覽器本地完成，私鑰不會上傳；但匯出檔案是明文，請自行妥善保管。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
