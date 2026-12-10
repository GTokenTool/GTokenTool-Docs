---
description: 把 LP 代幣傳送到黑洞地址，永久銷燬這部分流動性。
---

# TON銷燬流動性教程

銷燬流動性工具用於把錢包裡的 STON.fi LP 代幣傳送到黑洞地址，從流通中永久移除。銷燬後沒人能再贖回這些 LP，池中對應的流動性會永久鎖定；這是**不可逆**操作。

平臺服務費為 **2 TON/錢包操作**，鏈上 Gas 另付；支援連線錢包，也支援匯入私鑰或助記詞在本地簽名。

## 準備事項

1. 持有 LP 的錢包，或準備匯入的私鑰/助記詞。
2. 確認這部分 LP 不再需要贖回；銷燬後無法恢復。
3. 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付。
4. 建議先用少量 LP 試一筆，確認操作和頁面提示無誤。

## 操作步驟

### 1. 開啟銷燬流動性頁

開啟頁面：[https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

頁面頂部可以選擇操作模式：

* **錢包操作**：使用已連線的錢包，每一步籤一次名；
* **私鑰操作**：匯入私鑰或助記詞，在本地簽名。

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="銷燬流動性"><figcaption><p>銷燬流動性頁面</p></figcaption></figure>

### 2. 找到 LP 倉位並選擇

連線錢包或匯入錢包後，點「重新整理」，頁面會在「我的流動性」裡列出地址持有的池子、LP 餘額和佔比。核對池子後點「選擇」。

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="LP 倉位"><figcaption><p>紅框：選擇要銷燬的 LP 倉位</p></figcaption></figure>

### 3. 輸入銷燬數量並確認不可逆

選擇 25%、50%、75%、100%，或輸入自定義 LP 數量。頁面會顯示待銷燬的 LP、永久鎖定的價值，以及「銷燬會把 LP 轉到黑洞地址，沒人能再取回」的提示。

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="銷燬數量"><figcaption><p>紅框：選擇 100% 或輸入數量；下方是不可逆提示</p></figcaption></figure>

### 4. 簽名銷燬

核對池子、LP 數量和無常損失提示後，點選「從 N 個錢包銷燬 LP」，在錢包裡確認交易。完成後到 TON 區塊瀏覽器核對，LP 餘額會減少。

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="銷燬按鈕"><figcaption><p>紅框：核對後點「從 1 個錢包銷燬 LP」</p></figcaption></figure>

## 結果與注意事項

* 交易成功後，LP 代幣被髮送到黑洞地址，這部分流動性永久留在池子裡，無法再贖回。
* 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付；多個錢包分別簽名、分別計費。
* 銷燬不會燒掉池子裡的代幣，只會銷燬對應的 LP 憑證；池子裡的資產仍然存在，但這份份額的控制權永久放棄。
* 銷燬不可逆，簽名前確認池子、LP 數量和對專案的影響。

## 常見問題

### Q: 銷燬 LP 會燒掉池子裡的代幣嗎？

**A:** 不會。代幣仍在池中，但對應份額的 LP 憑證被永久銷燬，因此這部分流動性無法再被贖回。

### Q: 銷燬後還能恢復嗎？

**A:** 不能。LP 會轉到黑洞地址，沒有任何人能取回，操作不可逆。

### Q: 銷燬和移除流動性有什麼區別？

**A:** 移除流動性會銷燬 LP 並贖回兩側資產；銷燬流動性只銷毀 LP，把對應的流動性永久鎖在池子裡。

### Q: 銷燬收多少服務費？

**A:** 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付，以錢包確認頁顯示的金額為準。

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
