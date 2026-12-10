---
description: 給已有的 STON.fi 資金池新增流動性，按池子比例自動匹配另一側。
---

# TON新增流動性教程

新增流動性工具用於往**已經存在**的 STON.fi 資金池裡加池：選擇交易對，輸入任意一側數量，頁面會按當前池子比例自動匹配另一側，確認後拿到 LP。適合在池子建立後繼續加倉。

平臺服務費為 **2 TON/錢包操作**，鏈上 Gas 另付；支援連線錢包，也支援匯入私鑰或助記詞在本地簽名。

## 準備事項

1. Tonkeeper 錢包（[Tonkeeper錢包安裝教程](https://docs.gtokentool.com/tw/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)），或準備匯入的私鑰/助記詞。
2. 目標池子已經存在，並且你知道要加池的交易對（例如 TON / USD₮）。
3. 錢包裡有 TON 和對應的 Jetton，按池子比例準備兩側資產。
4. 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付。

## 操作步驟

### 1. 開啟新增流動性頁

開啟頁面：[https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="新增流動性"><figcaption><p>新增流動性頁面</p></figcaption></figure>

### 2. 選擇交易對

在「選擇交易對」裡確認基礎代幣和報價代幣，並選擇對應的 STON.fi 池子。

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="選擇交易對"><figcaption><p>紅框：確認 TON / USD₮ 等交易對</p></figcaption></figure>

### 3. 設定投入數量

在「設定投入數量」裡填寫其中一側的數量：

* **自動計算**：填一側，另一側按當前池子比例自動匹配；
* **手動輸入**：兩側都手動填，比例偏離池子較多時頁面會提示。

加池後按你的 LP 份額獲得 LP 代幣。

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="設定投入數量"><figcaption><p>紅框：在 TON 或 USD₮ 一側填數量</p></figcaption></figure>

### 4. 核對交易預覽

右側「交易預覽」會顯示本次投入的兩側數量、預計獲得的 LP、加池後的 LP 佔比、滑點、服務費和網路 Gas。

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="交易預覽"><figcaption><p>交易預覽：投入數量、預計 LP、滑點和服務費</p></figcaption></figure>

### 5. 新增流動性

點選「新增流動性」，在錢包裡確認交易。等待上鍊完成後，LP 會進入你的錢包，池子兩側儲備同步增加。

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="新增流動性按鈕"><figcaption><p>紅框：連線錢包後點「新增流動性」</p></figcaption></figure>

## 結果與注意事項

* 錢包確認後，頁面顯示交易成功和 LP 數量，即表示新增完成；可以在 STON.fi 或 TON 區塊瀏覽器核對。
* 兩側資產按池子當前比例匹配；只填一側時，另一側由頁面自動計算。
* 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付；具體以頁面和錢包確認頁為準。
* 加池後 LP 的價值會隨池中資產比例變化，包含無常損失因素；手續費收益體現在 LP 價值裡。

## 常見問題

### Q: 兩邊數量必須價值相等嗎？

**A:** 頁面會按池子當前比例自動匹配另一側，保持兩側價值大致相等；手動填寫偏離比例較多時，頁面會提示。

### Q: 新增流動性收多少服務費？

**A:** 平臺服務費 2 TON/錢包操作，鏈上 Gas 另付，以錢包確認頁顯示的金額為準。

### Q: 加池後怎麼撤出？

**A:** 使用 [TON移除流動性教程](https://docs.gtokentool.com/tw/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng)，選擇 LP 倉位和撤出比例即可贖回兩側資產。

### Q: 收益從哪裡來？

**A:** 來自池子的交易手續費，體現在 LP 代幣價值增長裡；頁面不單獨顯示每日收益。

### Q: 可以給多個錢包加池嗎？

**A:** 可以。頁面支援錢包操作和私鑰操作，匯入多個錢包時每個錢包分別簽名、分別計算服務費。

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
