---
description: Sui 鏈一鍵發幣：連線錢包填寫引數，簽名即可發行。
---

# Sui鏈代幣建立教程

GTokenTool 的 Sui 發幣工具無需寫程式碼：連線錢包、填寫名稱與符號、上傳 Logo，簽名一次即可把代幣發到 Sui 鏈上。名稱、符號與精度會寫進鏈上後設資料，發行後無法修改；發行總量決定首次鑄幣的數量。

平臺服務費為 **10 SUI / 筆**，網路 Gas 另付。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui Wallet 錢包（現名 Slush）：[Sui Wallet 錢包安裝使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 沒有安裝這兩個錢包時，歐易 Web3 錢包也支援。
3. 錢包內至少準備 **11 SUI**：服務費 10 SUI，另需覆蓋網路 Gas；餘額不足會導致發行失敗。
4. 手機發幣建議使用歐易 Web3 錢包，不要用 TP 錢包，TP 不能傳 Logo。

## 操作步驟

### 1、開啟建立代幣頁並連線錢包

建立代幣：[https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

進入頁面後，右上角確認網路為 **主網**，點選「連線錢包」，在彈出的錢包外掛裡授權。連線成功後，右上角會顯示你的錢包地址。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角連線錢包"><figcaption><p>右上角確認主網並點選「連線錢包」</p></figcaption></figure>

### 2、填寫基礎資訊

頁面「基礎資訊」區需要填四項：

* **代幣名稱：**&#x6700;多 32 個字元，只能用英文、數字與英文標點。
* **代幣符號：**&#x38; 個字元以內，且首字元不能是數字。
* **代幣精度：**&#x63A8;薦 9；精度 9 時總量上限 10,000,000,000。
* **發行總量：**&#x53EA;填整數，全部鑄到當前連線的錢包。

<figure><img src="../.gitbook/assets/token-step2.png" alt="填寫基礎資訊"><figcaption><p>基礎資訊：名稱、符號、精度、發行總量</p></figcaption></figure>

### 3、上傳 Logo 與簡介（可選）

* **代幣 Logo（必填）：**&#x652F;持 PNG / JPG / GIF / WebP，可上傳圖片或直接貼上圖片連結；建議使用正方形圖（1000×1000）。
* **代幣簡介（可選）：**&#x5199;一段專案介紹，最多 320 個字元，會連同 Logo 一起寫進後設資料。

### 4、選擇功能選項

「功能選項」會改變鏈上合約的能力，發行之後不能追加，請按需要選擇：

* **開啟黑名單：**&#x53D1;行後可在「代幣管理 → 拉黑」裡把指定地址加入黑名單。
* **自定義尾號：**&#x5C3E;號會作為模組名的一部分寫進合約，只能用小寫字母。

<figure><img src="../.gitbook/assets/token-step4.png" alt="功能選項"><figcaption><p>功能選項：黑名單、自定義尾號</p></figcaption></figure>

### 5、確認發行並簽名

核對「部署費用：**10 SUI**」（網路 Gas 另付），點選「發行」，在錢包中確認授權並支付費用：

<figure><img src="../.gitbook/assets/token-step5.png" alt="發行按鈕與費用"><figcaption><p>發行區：部署費用 10 SUI</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-32-18.png" alt="錢包確認交易"><figcaption><p>在錢包中確認交易</p></figcaption></figure>

簽名成功後，頁面會顯示交易雜湊，說明代幣已經發行上鍊：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-32-47.png" alt="建立成功"><figcaption><p>發行成功，頁面顯示交易雜湊</p></figcaption></figure>

點選雜湊可以在 [Sui 瀏覽器](https://suiscan.xyz/) 檢視交易與代幣資訊：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-43.png" alt=""><figcaption><p>Suiscan 中的代幣頁面</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-26.png" alt="" width="497"><figcaption><p>Suiscan 中的代幣資訊</p></figcaption></figure>

## 結果與注意事項

* 頁面顯示交易雜湊，且能在 Suiscan 查到該筆交易，即表示發行成功。
* 服務費為 **10 SUI / 筆**，網路 Gas 另付；餘額不足會直接失敗。
* 名稱、符號、精度與功能選項會寫進鏈上合約，**發行後無法修改或追加**，提交前請仔細核對。
* 初始總量會全部鑄到當前連線的錢包；發行完成後可在「代幣管理」裡增發或修改後設資料。
* 首次發行建議先用少量引數測試，確認無誤後再正式發行。

## 常見問題

### Q: 代幣發行後還能修改名稱、符號或總量嗎？

**A:** 名稱、符號與精度不能修改；初始總量由發行時決定。後續可通過「代幣管理 → 鑄造代幣」增發，但需要持有增發許可權。

### Q: 為什麼必須上傳 Logo？

**A:** Logo 會隨後設資料寫入鏈上，錢包與區塊瀏覽器會讀取它來顯示代幣圖示；留空會導致發行失敗。

### Q: 開啟黑名單和自定義尾號有什麼用？

**A:** 黑名單讓代幣具備拉黑能力，發行後可在「代幣管理 → 拉黑」裡操作；自定義尾號會寫進模組名，方便在瀏覽器裡辨認。兩者發行後都不能追加。

### Q: 建立代幣收多少服務費？

**A:** 當前為 **10 SUI / 筆**，另付網路 Gas，具體以頁面「部署費用」顯示為準。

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
