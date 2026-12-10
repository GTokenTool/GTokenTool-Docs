---
description: 用固定單價發行打新，支援轉賬即鑄造，或只允許幣安 AI 專屬錢包參與。
---

# 建立打新（符文 / 銘文）

打新（也常被叫作符文、銘文）是一種“轉賬即鑄造”的發行方式：使用者給合約地址轉一筆原生幣，合約按「單價 × 份數」立刻把代幣發到使用者地址，不用授權、不用等第二筆。

GTokenTool 的打新工具把這個過程做成了一張表單：填代幣地址、單價、每份數量和收款地址即可部署。支援**普通打新**和**幣安 AI 專屬**兩種參與方式，並可選設定總鑄造數量與單地址上限。



支援兩種參與方式：**普通打新**任何錢包都可以參與；**幣安 AI 專屬**只接受持有 Binance Agent ID 的錢包，網頁只提供複製給幣安 AI 的指令，目前僅支援 BNB Chain 主網和測試網。



## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），錢包裡準備少量原生幣支付部署費與 Gas。
2. 要用來發行的 ERC-20 代幣，並且建立者錢包持有足夠數量：
   * 打新會按使用者鑄造的份數把代幣發給使用者，建立者需要先授權代幣給即將部署的合約。
   * 建議按「總鑄造數量 × 每份數量」準備，未設定總量時至少準備足夠覆蓋實際售賣的數量。
3. 代幣交易需要關閉。否則使用者可以先把打新裡的代幣加池套利，再回來參與。
4. 代幣所有權不能丟失，否則合約可能無法正常發放。

## 操作步驟

### 1. 連線錢包並選擇網路

開啟 [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56)，在右上角連線錢包。頁面頂部的網路就是本次部署使用的鏈，切換網路後服務費與可用功能會跟著變化。

<figure><img src="../.gitbook/assets/mx-runes-form.png" alt=""><figcaption><p>填寫打新引數</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-runes-ai.png" alt=""><figcaption><p>選擇幣安 AI 專屬</p></figcaption></figure>

### 2. 填寫打新引數

<figure><img src="../.gitbook/assets/mx-runes-form.png" alt=""><figcaption><p>填寫代幣地址、單價、每份數量與收款地址</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-runes-ai.png" alt=""><figcaption><p>普通打新或幣安 AI 專屬</p></figcaption></figure>

以 BNB Chain 為例，填寫：

* **代幣地址（BNB 計價）**：要發行的 ERC-20 代幣合約地址。填入後頁面會自動讀取名稱、簡稱和精度。
* **單價**：使用者鑄造一份需要支付多少 BNB。
* **每份數量**：一份對應多少個代幣。按代幣精度換算，例如代幣精度為 18，填 `10000` 表示一份 1 萬個。
* **收款地址**：使用者鑄造時支付的 BNB 會即時進入這個地址。

### 3. 進階設定（可選）

開啟「高階：設定總鑄造數量與單地址上限」後，可以限制：

* **總鑄造數量（份）**：一共能鑄造多少份。
* **單地址鑄造上限（份）**：每個地址最多能鑄造多少份，用來防止單個地址搶完。

<figure><img src="../.gitbook/assets/mx-runes-advanced.png" alt=""><figcaption><p>設定總量與單地址上限</p></figcaption></figure>

### 4. 核對費用並建立

頁面底部會顯示：

* **部署服務費**：按當前鏈計價，以頁面顯示為準。
* **平臺手續費**：按打新銷售額收取 2%。
* **打新要準備的代幣數量**：按當前總量和每份數量計算。

確認無誤後點擊 `確認建立`，在錢包裡支付部署費和 Gas。部署成功後打新會立即開放鑄造。

<figure><img src="../.gitbook/assets/mx2-runes-submit.png" alt=""><figcaption><p>核對部署費後點提交，在錢包裡確認</p></figcaption></figure>

## 結果與注意事項

* 每個打新都有自己的詳情頁，可以直接把連結發給使用者參與。
* 在 [我的打新](https://www.gtokentool.com/createInscription/list?chainId=56) 可以檢視已售進度，並隨時 `關閉鑄造` 或 `開啟鑄造`。關閉後不再接受新的鑄造，已經發出去的代幣不受影響。
* 全部專案會出現在 [打新列表](https://www.gtokentool.com/fwlist)，使用者可以按代幣地址搜尋。

<figure><img src="../.gitbook/assets/mx-runes-mine.png" alt=""><figcaption><p>在「我的打新」管理鑄造狀態</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-runes-list.png" alt=""><figcaption><p>打新列表</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-runes-detail.png" alt=""><figcaption><p>使用者看到的打新詳情頁</p></figcaption></figure>

## 常見問題

### Q: 打新、符文、銘文是同一個東西嗎？

**A:** 在本平臺裡指的是同一類產品：固定單價、轉賬即鑄造。頁面統一叫“打新”，老使用者也常叫“符文”或“銘文”。

### Q: 使用者支付的錢會經過平臺嗎？

**A:** 不會。使用者鑄造時支付的原生幣會即時進入你填的收款地址，平臺只按銷售額收取 2% 手續費。

### Q: 建立後還能改單價、每份數量或總量嗎？

**A:** 不能。這些引數寫在合約裡，建立後只能開關鑄造。需要改引數只能重新建立一個打新。

### Q: 為什麼一定要關閉代幣交易？

**A:** 打新合約按固定單價發幣。如果代幣已經在池子裡交易，使用者可以先在池子買入再參與打新，或把打新拿到的代幣立刻砸回池子套利，打新價格就失去意義。

### Q: 普通打新和幣安 AI 專屬有什麼區別？

**A:** 普通打新任何錢包都能直接轉賬參與；幣安 AI 專屬在合約層只接受持有 Binance Agent ID 的錢包，網頁只提供複製給幣安 AI 的指令，不顯示直接鑄造按鈕。

### Q: 建立失敗一般是什麼原因？

**A:** 常見原因是錢包原生幣不夠支付部署費、代幣餘額或授權不足、代幣仍可交易，或填寫的地址不是 ERC-20 合約。頁面會在提交前直接列出原因。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
