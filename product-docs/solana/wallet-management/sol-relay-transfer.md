---
description: 通過本地生成的中轉地址多次跳轉發送 SOL；服務費 0.0001 SOL/中轉地址。
---

# SOL中轉轉賬教程

GTokenTool 的**中轉轉賬**（平臺側欄在**批次工具**模組）通過本地生成的多箇中轉地址，將 SOL 從付款錢包經若干跳後送到最終接收地址。適合需要降低直接關聯的轉賬路徑。

服務費為 **0.0001 SOL / 中轉地址**。另有每跳基礎網路費約 **0.000005 SOL**，以及可選的 Jito 賄賂小費（預設 0.0001，也可選高速 0.0003、極速 0.0008 或自定義）。到賬約等於：輸入金額 − 服務費 × 中轉數 − 每跳基礎費 − 每跳 Jito 小費。

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），或付款私鑰。
2. 最終接收地址（請反覆核對；勿從不明「最近轉賬」記錄複製）。
3. 付款錢包 SOL 充足：覆蓋轉賬本金、服務費、網路費與 Jito 小費。
4. 網路選擇 **Solana Mainnet**。演示截圖可能未真正連線，實際請選主網。

## 操作步驟

### 1. 開啟中轉轉賬並選擇付款來源

開啟頁面：[https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

付款錢包可選「錢包」或「私鑰」。連線或匯入後可點「重新整理」。

<figure><img src="../../.gitbook/assets/07-relay-source.png" alt="付款來源"><figcaption><p>付款來源：錢包或私鑰；右側為轉賬路徑</p></figcaption></figure>

### 2. 填寫轉賬數量、次數與最終接收地址

* **轉賬數量**：例如預設 0.1 SOL。
* **最終接收錢包**：填入終點地址。
* **轉賬次數**：快捷 10 / 50 / 100 / 200 / 500，或自定義（即中轉地址個數）。

下方會顯示預估損耗 GAS、預估服務費與預估到賬金額。請確保預估到賬足夠（過小可能導致失敗）。

<figure><img src="../../.gitbook/assets/07-relay-params.png" alt="轉賬引數"><figcaption><p>轉賬數量、最終接收錢包與轉賬次數</p></figcaption></figure>

### 3. 設定 Jito 小費與交易回滾（可選）

賄賂小費可選預設 0.0001、高速 0.0003、極速 0.0008，或自定義。「交易回滾」預設關閉；開啟後失敗不收 Gas，但需支付更高 Jito 捆綁小費（頁面提示實測約 0.0008 SOL 以上），一般建議不開啟。

<figure><img src="../../.gitbook/assets/07-relay-tip.png" alt="進階設定"><figcaption><p>交易回滾與賄賂小費</p></figcaption></figure>

### 4. 生成中轉錢包並務必儲存助記詞

點選「生成中轉錢包」。工具在**本地**生成中轉路徑。

{% hint style="danger" %}
生成後請立即下載/離線儲存中轉錢包助記詞。助記詞等同私鑰。未儲存就繼續轉賬，一旦中斷可能導致資金滯留在中轉地址且難以恢復。也可使用「已有助記詞？恢復任務」在中斷後繼續。
{% endhint %}

<figure><img src="../../.gitbook/assets/07-relay-generate.png" alt="生成中轉錢包"><figcaption><p>生成中轉錢包；也可用「恢復任務」繼續中斷的轉賬</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/07-relay-transfer-restore-modal.png" alt="恢復中斷任務"><figcaption><p>恢復中斷的任務：貼上 12/24 個單詞</p></figcaption></figure>

### 5. 確認路徑並開始轉賬

路徑示意：起點 → N 箇中轉地址 → 終點。再次確認助記詞已儲存、接收地址無誤後發起轉賬，並在錢包中籤名。費用行：**0.0001 SOL / 地址**。

<figure><img src="../../.gitbook/assets/07-relay-path.png" alt="轉賬路徑與費用預估"><figcaption><p>轉賬路徑與費用預估</p></figcaption></figure>

{% hint style="info" %}
此工具在本地執行。請離線儲存中轉助記詞；平臺不會替你保管。
{% endhint %}

## 結果與注意事項

* 終點地址收到預估附近的 SOL，且可在 [Solscan](https://solscan.io) 追蹤路徑，即表示完成。
* 實際網路費可能略有波動。
* 丟失中轉助記詞且任務中斷時，可能無法繼續或找回滯留資金。

## 常見問題

### Q: 和普通轉賬有什麼區別？

**A:** 普通轉賬直接從 A 到 B；中轉轉賬會經過本地生成的多箇中轉地址再到達終點。

### Q: 要給每個中轉地址預先打 SOL 嗎？

**A:** 不需要。由工具按路徑執行；請保證付款錢包餘額覆蓋全部費用與本金。

### Q: 中途失敗了怎麼辦？

**A:** 若已儲存助記詞，可用「已有助記詞？恢復任務」繼續。未儲存則風險極高。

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
