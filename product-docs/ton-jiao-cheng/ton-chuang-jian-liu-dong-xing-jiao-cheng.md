---
description: 在 STON.fi 為 TON 代幣建立流動性池並設定初始價格。
---

# TON建立流動性教程

建立流動性工具用於在 STON.fi 上為 TON 和某個 Jetton 建立交易對：選擇代幣、填入兩側數量，第一筆存入的比例決定初始價格，確認後在錢包裡簽名即可建池並獲得 LP。適合代幣發行後第一次開盤。

平臺服務費為 **2 TON/錢包操作**，鏈上 Gas 另付；支援連線錢包，也支援匯入私鑰或助記詞在本地簽名。

## 準備事項

1. Tonkeeper 錢包（[Tonkeeper錢包安裝教程](https://docs.gtokentool.com/tw/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)），或準備匯入的私鑰/助記詞。
2. 錢包裡有足夠的 TON 和要配對的 Jetton，兩側價值按你計劃的開盤價準備。
3. 目標 Jetton 的主合約地址。
4. 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付；匯入多個錢包時按錢包數量計費。

## 操作步驟

### 1. 開啟建立流動性頁

開啟頁面：[https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="建立流動性"><figcaption><p>建立流動性頁面</p></figcaption></figure>

### 2. 準備錢包

* **已連線錢包**：直接使用右上角連線的錢包，不需要再填私鑰；
* **私鑰/助記詞**：在錢包區匯入，金鑰只用於本地簽名，不上傳。

匯入後頁面會顯示錢包地址和 TON 餘額。

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="準備錢包"><figcaption><p>連線錢包或在下方匯入私鑰/助記詞</p></figcaption></figure>

### 3. 選擇 DEX

在「DEX 選擇」裡確認 **STON.fi**。目前只支援 STON.fi，其他 DEX 還在接入中。

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="選擇 DEX"><figcaption><p>紅框：選擇 STON.fi</p></figcaption></figure>

### 4. 設定 Token A 和 Token B

* **Token A**：預設是 TON 原生幣，填入要放入池子的 TON 數量；
* **Token B**：搜尋或貼上 Jetton 主合約地址，填入要放入池子的代幣數量；
* 頁面會根據兩側數量計算**預計初始價格**和**預計獲得 LP**。

第一筆存入的比例就是池子的初始價格。例如放入 100 TON 和 10,000 個代幣，初始價格就是 1 TON = 100 個代幣。

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="設定 Token A/B"><figcaption><p>紅框：選擇 Token B，再填兩側數量</p></figcaption></figure>

### 5. 核對滑點與費用

* **滑點（%）**：預設 1%，預計獲得的 LP 會按這個比例下調，作為最少拿到的 LP；
* **服務費**：每個錢包操作 2 TON，另付鏈上 Gas；
* 確認錢包裡 TON 和 Jetton 餘額充足。

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="滑點與費用"><figcaption><p>紅框：滑點；下方是服務費說明</p></figcaption></figure>

### 6. 建立流動性

點選「建立流動性」，在錢包裡確認交易。等待上鍊完成後，池子會出現在 STON.fi，LP 會進入你的錢包。

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="建立流動性按鈕"><figcaption><p>紅框：建立流動性；連線錢包並填完資訊後按鈕可用</p></figcaption></figure>

## 結果與注意事項

* 錢包確認後，頁面顯示池子資訊和 LP 數量，即表示建立成功；可以在 STON.fi 或 TON 區塊瀏覽器核對。
* 初始價格由第一筆存入比例決定；建池後可以通過新增/移除流動性和交易改變池子比例，但不能直接改價格。
* 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付；匯入多個錢包時按錢包數量計費。
* 建池前確認代幣合約地址和數量，建立後池子裡的資產按份額鎖定，撤出需要通過移除流動性操作。

## 常見問題

### Q: 初始價格怎麼定？

**A:** 由第一筆存入的兩側數量比例決定。放入 100 TON 和 10,000 個代幣，初始價格就是 1 TON = 100 個代幣。

### Q: 建立池子要多少錢？

**A:** 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付，以錢包確認頁顯示的金額為準。

### Q: 和直接在 STON.fi 建池有什麼區別？

**A:** 這裡把選擇代幣、填數量、計算初始價格和 LP 放在一個頁面，並支援匯入錢包批次操作；平臺收 2 TON/錢包操作服務費。直接在 STON.fi 操作不收取這筆服務費，但步驟更多。

### Q: 建立後還能改初始價格嗎？

**A:** 不能直接改。價格由池子當前兩側資產比例決定，後續只能通過新增/移除流動性和交易改變比例。

### Q: 支援其他 DEX 嗎？

**A:** 目前只支援 STON.fi，其他 DEX 還在接入中。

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
