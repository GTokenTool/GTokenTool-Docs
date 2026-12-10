---
description: 在建立 PancakeSwap V2 流動性池的同時，用多個錢包完成首筆買入：建池與買入打包進同一個區塊。
---

# 建池同時搶買（僅 BNB）

代幣發出來沒有價格，是因為還沒有交易對——價格只存在於流動性池裡。**建池同時搶買**把「建立 V2 流動性池」和「多個錢包首筆買入」編成一批交易，建池那筆和各錢包的買入儘量落在同一個區塊裡，減少機器人插隊的時間差。

整個過程**不需要連線瀏覽器錢包**：建池和平臺費由你填寫的建立錢包私鑰發起，買入錢包也通過匯入私鑰或生成來新增，私鑰只在本地簽名。

## 準備事項

1. 一臺電腦或者一部手機。
2. BSC 錢包（[小狐狸 MetaMask 安裝教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 建立錢包私鑰：負責建池、支付平臺費和 Gas。
4. TokenA（計價幣）和 TokenB（專案代幣）的地址與加池數量。
5. 參與首買的錢包私鑰和各自的買入金額。
6. 平臺服務費 0.005 BNB/地址，由建立錢包統一支付；每個買入錢包再預留約 0.001 BNB Gas。

## 操作步驟

### 1. 開啟頁面並確認網路

進入 [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56)，確認右上角網路是 **BNB Chain**。

頁面不需要連線錢包，建池錢包通過第 2 步的私鑰匯入。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-01.png" alt=""><figcaption><p>建池同時搶買：建池與多錢包首買同區塊完成</p></figcaption></figure>

### 2. 輸入建立錢包私鑰

在「建立流動性錢包私鑰」裡填入私鑰（64 位十六進位制，可帶 0x）。

下方會顯示這個私鑰對應的**錢包地址**和 **BNB 餘額**。建池、平臺費和建立錢包自己的買入 Gas 都從這筆錢裡出，餘額要充足。

{% hint style="danger" %}
請使用全新的建池錢包，不要用長期存放資產的錢包；私鑰只在本地簽名，不上傳、不落盤。
{% endhint %}

<figure><img src="../.gitbook/assets/kunbang-liqbuy-02.png" alt=""><figcaption><p>輸入建立錢包私鑰，頁面顯示地址和 BNB 餘額</p></figcaption></figure>

### 3. 填寫流動性引數

* **TokenA**：計價幣，預設 WBNB，可從下拉選常用幣，或直接貼上 ERC-20 合約地址。
* **TokenA 數量**：建池要放入的計價幣數量。
* **TokenB 地址**：你發行的代幣合約地址。
* **TokenB 數量**：建池要放入的專案代幣數量。

兩個數量決定開盤價格：`TokenA 數量 ÷ TokenB 數量` 就是初始價格。填好後頁面會顯示代幣簡稱、精度和錢包餘額。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-03.png" alt=""><figcaption><p>填寫 TokenA / TokenB 的地址和加池數量</p></figcaption></figure>

### 4. 設定交易開關（可選）

如果 TokenB 合約有「開啟交易」之類的無參方法（例如 `openTrading`），可以勾選「交易開關」，填入方法名。建池後會呼叫這個方法，避免建池後還需要手動去開交易。

不確定 TokenB 有沒有這個方法時，保持不勾選。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-03b.png" alt=""><figcaption><p>交易開關：建池後呼叫 TokenB 的無參方法開啟兌換</p></figcaption></figure>

### 5. 匯入或生成買入錢包

在「買入引數設定 · 工具箱」裡點「生成錢包」或「匯入錢包」：

* 每個錢包的買入金額直接填在表格的「買入金額」列裡，每一行都要填；
* 數量相同可用「統一買入金額」+「應用到全部」；
* 每個錢包預留約 0.001 BNB 作為 Gas；
* 平臺服務費和建池費用由上面的建立錢包統一支付，表格裡的錢包只負責自己那一筆買入和 Gas。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-04.png" alt=""><figcaption><p>生成 3 個買入錢包，逐行填寫買入金額</p></figcaption></figure>

### 6. 點選「確認」

確認「服務費總計」（0.005 BNB/地址）和買入合計後點「確認」。

頁面會先整束模擬，任一筆不通過就停下，不花錢；模擬通過後本地簽名並提交：

1. 平臺服務費；
2. 授權 TokenB（如需要）；
3. 建立 V2 流動性池；
4. 各錢包首筆買入。

成功後「狀態」顯示 **已上鍊**，下方列出這一束的每一筆交易（以 3 個錢包為例共 6 筆），雜湊可點「區塊瀏覽器」檢視。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-05.png" alt=""><figcaption><p>建池與買入成功：平臺費、建池和各錢包買入已同區塊打包</p></figcaption></figure>

## 結果與注意事項

* 建池與各錢包首筆買入儘量落在同一個區塊，拿到較早的買入位；這是降低時間差，不是保證買到最低價。
* 平臺服務費 0.005 BNB/地址，由建立錢包統一支付；每個買入錢包另留 Gas。
* 建池前會整束模擬，任一筆不通過就停下、不花錢；模擬通過後才提交。
* 私鑰只在本地簽名，不上傳伺服器。建議使用全新錢包，完成後及時更換。
* 頁面支援 BNB Chain 主網和測試網，但測試網沒有真實的同區塊打包服務，正式發幣請以主網為準。

## 常見問題

### Q: 為什麼建池同時搶買會失敗？

**A:** 常見原因是建立錢包的 BNB 不夠覆蓋平臺費、建池和 Gas，或某個買入錢包的 BNB 不足。頁面會指出是第幾筆沒過；模擬階段不會花錢。

### Q: 服務費怎麼算？

**A:** 平臺服務費 0.005 BNB/地址，由建立錢包統一支付；建池 Gas 和各買入錢包自己的 Gas 另計。最多支援 46 個錢包。

### Q: 加池數量有比例要求嗎？

**A:** 沒有強制限制。TokenA 數量 ÷ TokenB 數量 就是初始價格，按你的經濟模型和預期開盤價設定即可。

### Q: 交易開關一定要填嗎？

**A:** 只有 TokenB 合約裡有「開啟交易」類的無參方法時才需要；沒有就留空，不影響建池和買入。

### Q: 這個頁面支援測試網嗎？

**A:** 頁面支援 BNB Chain 主網和測試網，但正式發幣請以主網為準；測試網沒有真實的同區塊打包服務，實際表現可能不同。

### Q: 私鑰安全嗎？

**A:** 私鑰只在本地簽名，不上傳伺服器。請使用專門的新錢包，建池完成後及時更換。

## 連線 GTokenTool

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/GTokenTool/GTokenTool-Docs)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
