---
description: 用資金錢包批次建立新地址並順序買入代幣；預設開啟「買入後轉回主錢包」。
---

# Pump新地址買入(↑Makers)教程

「新地址買入」會批次建立新的 Solana 地址，由同一個資金錢包為每個地址補款並買入代幣。買入逐個錢包順序執行。預設開啟「買入後轉回主錢包」時，買入的代幣會自動轉回主錢包，僅提升交易活躍度與獨立地址買入數量，不增加持幣地址數。頁面底部費用顯示 **0.001 SOL**；同頁指南另寫服務費 **0.001 SOL / 新錢包**。

## 準備事項

1. 電腦或手機，並已安裝 Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. 資金錢包私鑰（僅在官方頁面「02 錢包」中填寫；不要發給他人或貼進聊天）。
3. 要買入的代幣合約地址。
4. 資金錢包需留夠：各新地址注資緩衝、買入金額、小費、服務費與網路費；開啟歸集時還需 ATA 租金。
5. **費用**：表單底部寫「費用 0.001 SOL」；指南寫「服務費 0.001 SOL / 新錢包」。賄賂小費檔位 **預設0.0001** / **高速0.0003** / **極速0.0008** SOL，也可自定義。

## 操作步驟

### 1. 開啟新地址買入頁面

開啟：[https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

頁面標題為「新地址買入」。頂欄確認 **Solana Mainnet**；未連線時可見 **Connect**。預設「買入後轉回主錢包」為開啟狀態。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="新地址買入未連線整頁（歸集開啟）"><figcaption><p>未連線時的整頁：買入代幣、資金錢包、買入引數與執行引數；「買入後轉回主錢包」預設開啟</p></figcaption></figure>

### 2. 選擇買入代幣與 DEX

在「01 買入代幣」中，按佔位「請選擇或輸入代幣地址」填寫代幣。DEX 選擇預設為 **Pump**（本教程未改動該下拉）。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="買入代幣與 DEX 空表單"><figcaption><p>在買入代幣中選擇或輸入地址；DEX 選擇顯示為 Pump</p></figcaption></figure>

### 3. 填寫資金錢包私鑰

在「02 錢包」中，於「私鑰」輸入框按提示「請輸入私鑰」填寫資金錢包私鑰。可點「刷新余額」核對錢包地址、SOL 餘額與 TOKEN 餘額（空狀態顯示為 --）。

{% hint style="warning" %}
請只在官方頁面填寫私鑰，不要把私鑰發給他人或貼進聊天。填寫後建議先刷新余額再繼續。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="資金錢包私鑰空輸入"><figcaption><p>在「私鑰」中填寫資金錢包；未填寫時地址與餘額為 --</p></figcaption></figure>

### 4. 設定買入引數與小費

在「03 買入引數」中設定：

* 買入地址數：可用預設 **4 / 40 / 100 / 500 / 1000**，或自定義錢包數。
* 「買入金額 · 隨機」：關閉時填寫統一「買入金額」（站點預設示例 0.00001 SOL）。
* 「買入後轉回主錢包」：本教程保持**開啟**。開啟時說明：買入的代幣會自動轉回主錢包，僅提升交易活躍度與獨立地址買入數量，不增加持幣地址數。若需把代幣留在新地址以增加持幣地址數，請見 Pump新地址買入(↑Holders)教程（同一工具，開關關閉）。
* 賄賂小費：選擇 **預設0.0001** / **高速0.0003** / **極速0.0008**，或自定義。

### 5. 核對費用並開始

「04 執行引數」中，未點選的按鈕為「開始」。按鈕下方說明（原文）：第一次點選生成新錢包並下載表格，第二次點選確認後才會開始交易。費用行顯示 **0.001 SOL**。本頁沒有單獨的「生成錢包」按鈕；等價操作就是未點選的「開始」。

同頁指南另寫：服務費 0.001 SOL / 新錢包；餘額預檢為「數量 ×（0.009 或 0.006 注資緩衝 + 買入金額 + 小費 + 服務費 + 0.000005），開啟歸集時再加 ATA 租金」。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="買入引數、開始按鈕與費用"><figcaption><p>設定買入地址數、金額、歸集開關與賄賂小費；核對「開始」旁說明與費用 0.001 SOL</p></figcaption></figure>

## 結果與注意事項

* 買入按新錢包**順序**執行，不是同一區塊捆綁。
* 預設開啟歸集時，代幣回到資金錢包，持幣地址數不因本工具增加。
* 「開始」第一次會生成新錢包並下載表格；第二次確認後才交易。請妥善儲存下載內容；本教程不展示已生成金鑰或已提交結果。
* 頁內 FAQ 寫「不會匯出私鑰檔案」，按鈕旁說明寫第一次點選會下載表格。請自行保管本地下載檔案。

## 常見問題

### Q: 「買入後轉回主錢包」開和關有什麼區別？

**A:** 開啟（本頁預設）：代幣自動轉回主錢包，主要增加活躍度與獨立地址買入次數。關閉：代幣留在新地址，可增加持幣地址數，系統會預留少量 SOL。關閉狀態的步驟見 Holders 教程。

### Q: 服務費是多少？

**A:** 表單底部寫費用 0.001 SOL；指南寫服務費 0.001 SOL / 新錢包。請保證資金錢包餘額能通過頁面的餘額預檢。

### Q: 為什麼沒有「生成錢包」按鈕？

**A:** 現網沒有單獨的「生成錢包」控制元件。按鈕「開始」旁說明：第一次點選生成新錢包並下載表格，第二次點選確認後才會開始交易。

### Q: 新錢包私鑰會不會匯出？

**A:** 頁內 FAQ 寫：不會；新錢包在頁面裡即時生成，日誌只顯示地址和雜湊，不會匯出私鑰檔案。按鈕旁說明則寫第一次點選會下載表格。請自行保管任何本地下載檔案。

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
