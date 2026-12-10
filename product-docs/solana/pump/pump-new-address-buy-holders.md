---
description: 同一「新地址買入」工具；關閉「買入後轉回主錢包」，代幣留在新地址以增加持幣地址數。
---

# Pump新地址買入(↑Holders)教程

本頁說明將「買入後轉回主錢包」**關閉**時的用法：買入的代幣留在新地址中，可提升交易活躍度與獨立地址買入數量，同時增加持幣地址數。開啟歸集（預設 ON）的寫法見 Pump新地址買入(↑Makers)教程。可開啟 [新地址買入](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)。頁面底部費用顯示 **0.001 SOL**；指南寫服務費 **0.001 SOL / 新錢包**。

## 準備事項

1. 電腦或手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. 資金錢包私鑰（僅在官方頁面填寫）。
3. 要買入的代幣合約地址。
4. 資金錢包需留夠注資緩衝、買入金額、小費、服務費、網路費；關閉歸集時系統還會在新地址預留少量 SOL。
5. **費用**：費用 **0.001 SOL**；指南「服務費 0.001 SOL / 新錢包」。賄賂小費檔位 **0.0001 / 0.0003 / 0.0008** SOL。

## 操作步驟

### 1. 開啟新地址買入

開啟：[https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

頁面標題為「新地址買入」。把「買入後轉回主錢包」關掉即可進入本頁所述狀態。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="新地址買入整頁（歸集關閉）"><figcaption><p>此處「買入後轉回主錢包」已關閉，代幣將留在新地址</p></figcaption></figure>

### 2. 選擇買入代幣與 DEX

在「01 買入代幣」填寫代幣地址；DEX 選擇預設為 **Pump**。這些控制元件不隨歸集開關變化。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="買入代幣與 DEX"><figcaption><p>填寫買入代幣；DEX 選擇顯示為 Pump</p></figcaption></figure>

### 3. 填寫資金錢包

在「02 錢包」填寫「私鑰」，可用「刷新余額」核對。

{% hint style="warning" %}
請只在官方頁面填寫私鑰。關閉歸集後新地址會持有代幣與預留 SOL，更要保管好第一次「開始」可能下載的表格。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="資金錢包空輸入"><figcaption><p>資金錢包私鑰輸入區；空狀態地址與餘額為 --</p></figcaption></figure>

### 4. 關閉歸集並設定引數

在「03 買入引數」設定買入地址數、買入金額，並將「買入後轉回主錢包」設為**關閉**。關閉時說明（原文）：買入的代幣將留在新地址中，可提升交易活躍度與獨立地址買入數量，同時增加持幣地址數，系統會預留少量 SOL，用於後續交易或歸集操作。選擇賄賂小費檔位。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="歸集關閉時的買入引數"><figcaption><p>「買入後轉回主錢包」關閉，並核對買入金額與賄賂小費</p></figcaption></figure>

### 5. 用「開始」生成並確認交易

現網**沒有**「生成錢包」按鈕。等價控制元件是未點選的「開始」。旁註（原文）：第一次點選生成新錢包並下載表格，第二次點選確認後才會開始交易。費用 **0.001 SOL**。

頁內 FAQ 另寫：新錢包的私鑰會儲存嗎？／不會。新錢包在頁面裡即時生成，日誌只顯示地址和雜湊，不會匯出私鑰檔案。按鈕旁說明則寫第一次點選會下載表格。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="未點選的開始按鈕與下載表格說明"><figcaption><p>未點選的「開始」及「第一次點選生成新錢包並下載表格」說明；本教程未點選該按鈕</p></figcaption></figure>

## 結果與注意事項

* 與 Makers 教程的區別在「買入後轉回主錢包」開關。
* 關閉歸集會增加持幣地址數，新地址需保留後續交易或歸集用的少量 SOL。
* 頁內 FAQ 寫不會匯出私鑰檔案，按鈕說明寫第一次點選會下載表格；請自行保管本地下載。

## 常見問題

### Q: 和 Makers 教程有何不同？

**A:** 僅歸集開關：Makers 預設開啟（代幣回主錢包）；本頁關閉（代幣留在新地址）。費用、DEX、開始按鈕邏輯相同。詳見 Makers 教程。

### Q: 有沒有「生成錢包」？

**A:** 沒有。請使用「開始」：第一次生成並下載表格，第二次確認後交易。

### Q: 私鑰到底會不會匯出？

**A:** FAQ 寫不會匯出私鑰檔案；按鈕說明寫第一次點選會下載表格。請自行保管本地下載檔案。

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
