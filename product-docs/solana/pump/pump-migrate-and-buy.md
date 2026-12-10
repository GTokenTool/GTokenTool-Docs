---
description: 在 pump.fun 聯合曲線上先買入，再遷移到 PumpSwap，並在同一 Jito Bundle 中從新池繼續買入。
---

# Pump遷移並買入教程

「Pump 遷移並買入」在已完成的 pump.fun 聯合曲線上先買入，再觸發遷移到 PumpSwap，並在同一個 Jito Bundle 中從新池繼續買入。內盤與外盤是兩套錢包表。黃色提示寫明地址上限與付費方。未連線時主操作為 **Connect**，不會出現「模擬交易結果」「捆綁買入」按鈕（這些文案出現在黃條與指南里）。頁面底部費用 **0.005 SOL**（單價）；指南寫服務費按全部錢包數計，由第一個外盤錢包一次付清。空表單沒有 DEX / PumpFun 選擇器。

## 準備事項

1. 電腦或手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. 已在聯合曲線上、準備遷移的代幣合約地址。
3. 內盤與外盤買入錢包，以及各自買入金額；第一個外盤錢包需能支付 Jito 小費與服務費，並簽名發起遷移。
4. **費用與上限**：
   * 黃條原文：內盤最多 **12** 個錢包；外盤上限隨內盤數量遞減（內盤 1–4 / 5–8 / 9–12 個時分別為 **6 / 4 / 2** 個）。Jito 小費與 **0.005 SOL / 錢包** 的服務費都由**第一個外盤錢包**支付；每個錢包仍需自備買入金額與網路費。
   * 指南原文：服務費 **0.005 SOL × 全部錢包數（內盤 + 外盤，VIP 0.001）**，由第一個外盤錢包在遷移交易裡一次付清；頁面底部 Fee 顯示的是單價。
   * 賄賂小費檔位 **0.0001 / 0.0003 / 0.0008** SOL。

## 操作步驟

### 1. 開啟 Pump 遷移並買入頁面

開啟：[https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

頁面標題為「Pump 遷移並買入」。未連線時可見 **Connect**。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="遷移並買入未連線整頁"><figcaption><p>未連線整頁：買入代幣、內盤/外盤錢包、加速小費與黃條說明；主操作為 Connect</p></figcaption></figure>

### 2. 輸入買入代幣

在「01 買入代幣」填寫代幣地址。本頁空表單沒有 DEX / PumpFun 選擇器（工具面向 Pump）。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="買入代幣空輸入"><figcaption><p>填寫要遷移並買入的代幣；無 DEX 下拉</p></figcaption></figure>

### 3. 配置內盤買入錢包

在「02 內盤買入錢包設定」點選「匯入錢包」，填寫購買數量。空狀態：還沒有匯入錢包，點「匯入錢包」新增。還可使用重新整理、全部刪除、轉賬、歸集。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="內盤買入錢包空表"><figcaption><p>內盤錢包列表為空時，匯入錢包並填寫購買數量；上限見黃條</p></figcaption></figure>

### 4. 配置外盤買入錢包

在「03 外盤買入錢包設定」同樣匯入錢包並填寫購買數量。第一個外盤錢包將支付服務費與 Jito 小費，並簽名發起遷移。

{% hint style="warning" %}
請保證第一個外盤錢包 SOL 充足。私鑰只在官方頁面匯入，不要發給他人。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="外盤買入錢包空表"><figcaption><p>外盤錢包列表；第一個外盤錢包承擔服務費、小費併發起遷移</p></figcaption></figure>

### 5. 閱讀黃條、設定小費

在「04 加速小費」選擇檔位。請完整閱讀黃色說明（原文要點）：內盤買入、遷移與外盤買入籤進同一個 Jito Bundle，按此順序執行，整包要麼一起上鍊，要麼一起失敗；內盤最多 12；外盤 6/4/2 視內盤數量；Jito 小費與 0.005 SOL/錢包服務費由第一個外盤錢包支付；「模擬交易結果」只做整包模擬，不廣播交易。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="加速小費與黃色說明"><figcaption><p>賄賂小費檔位與黃色地址上限、付費方說明</p></figcaption></figure>

### 6. 連線後再模擬與捆綁買入

未連線時，表單主操作是未點選的 **Connect**，不會顯示「模擬交易結果」或「捆綁買入」。指南「怎麼做」寫：先點「模擬交易結果」在 mainnet 整包模擬（不廣播），確認無誤後再點「捆綁買入」。連線錢包後，請按螢幕上實際出現的按鈕操作，並在錢包中確認。底部費用顯示 **0.005 SOL**（單價）。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="未連線時的 Connect 與費用"><figcaption><p>未連線時僅見 Connect 與費用 0.005 SOL；模擬/捆綁買入按鈕需連線後按頁面顯示操作</p></figcaption></figure>

## 結果與注意事項

* 內盤買入 → 遷移 → 外盤買入在同一 Bundle，全成或全敗。
* 地址上限與付費方以黃條為準；底部 Fee 是單價，總額按指南公式估算。
* 未連線時不會出現「模擬交易結果」「捆綁買入」按鈕。
* 本教程不展示已簽名或已提交結果。

## 常見問題

### Q: 內盤、外盤最多多少個錢包？

**A:** 黃條：內盤最多 12；外盤在內盤 1–4 / 5–8 / 9–12 時分別為 6 / 4 / 2。

### Q: 服務費誰付、怎麼算？

**A:** 黃條：Jito 小費與 0.005 SOL/錢包服務費由第一個外盤錢包支付。指南：0.005 SOL × 全部錢包數（內盤+外盤，VIP 0.001），在遷移交易裡一次付清；底部 Fee 為單價。

### Q: 為什麼看不到「模擬交易結果」？

**A:** 未連線錢包時表單只顯示 Connect。模擬與捆綁買入文案在黃條/指南中；連線後按頁面實際按鈕操作。

### Q: 有沒有 DEX 選擇？

**A:** 空表單沒有 DEX / PumpFun 選擇器。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
