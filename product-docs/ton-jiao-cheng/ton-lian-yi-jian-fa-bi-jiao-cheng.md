---
description: Ton 一鍵發幣流程拆解
---

# Ton鏈一鍵發幣教程

**Ton 一鍵發幣工具**是專為專案方及開發者打造的高效資產發行利器，旨在助力使用者在 Ton 鏈上極速建立個性化代幣。該工具憑藉**零程式碼門檻、極速鏈上確認及高度安全合規**等特點，支援自定義代幣引數並一鍵部署合約。

在 GTokenTool TON 站填寫代幣名稱、簡稱、精度、初始鑄造數量、簡介和 Logo，連線錢包簽署部署交易，即可在 TON 上發行 Jetton 代幣，不需要編寫程式碼。

## 影片教程

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## 準備事項

1. Tonkeeper 錢包（[Tonkeeper錢包安裝教程](https://docs.gtokentool.com/tw/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）。
2. 平臺服務費為 **5 TON**；鏈上 Gas 另付，以錢包確認頁顯示的金額為準。錢包裡需要準備 5 TON 服務費，再留一點 Gas。
3. 代幣 Logo：圖片不超過 1M，建議 256×256、透明背景的 PNG；也可以直接使用圖片連結。
4. 代幣資訊：全稱、簡稱、精度（預設 9）、初始鑄造數量、簡介（選填）。
5. 預設使用 TON 主網；測試網在網址後加 `?testnet`。

## 操作步驟

### 1. 連線錢包

打開發幣頁面 [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create)，點選右上角「連線錢包」。

在彈出的視窗選擇 **Wallets**，再選擇 **Tonkeeper**，回到錢包裡確認連線。

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>點選右上角「連線錢包」</p></figcaption></figure>

### 2. 填寫代幣資訊

**Logo：** 點選「上傳圖片」選擇本地圖片（最大 1M），也可以把圖片連結直接貼上到輸入框。建議使用 256×256、透明背景的 PNG。

**代幣全稱：** 代幣的名稱，例如 `GToken 教程示例`，允許帶空格，通常 1–3 個單詞。

**代幣簡稱：** 錢包餘額裡顯示的符號，例如 `GTD`，通常 3–5 個大寫字母。

**代幣精度：** 小數位數，預設 9 位，這也是 TON 的預設精度。

**建立的代幣數量：** 部署時一次性鑄造併發送到建立錢包的初始代幣數量，支援小數。

**簡介：** 選填，一句話介紹專案。

<figure><img src="../.gitbook/assets/ton-create-form-2026-12.png" alt=""><figcaption><p>填寫代幣資訊</p></figcaption></figure>

### 3. 核對費用並部署

頁面底部「費用明細」會列出平臺服務費 **5 TON**，鏈上 Gas 以錢包確認頁顯示的金額為準。

確認資訊無誤後點擊「部署」，在 Tonkeeper 中確認交易並支付費用，等待上鍊完成。（錢包彈窗標題可能顯示為 Keeper，是同一個錢包；還沒連線錢包時，按鈕會顯示為「連線錢包」，連線成功後才會變成「部署」。）

<figure><img src="../.gitbook/assets/ton3.png" alt=""><figcaption><p>在錢包裡確認交易</p></figcaption></figure>

### 4. 部署完成後

部署成功後會自動跳轉到代幣詳情頁，可以在那裡檢視合約地址、持有人和代幣資訊。

* 需要增發、修改名稱/簡稱/簡介，或放棄管理員許可權，可以在「管理代幣」裡操作。
* 新代幣不會自動出現在 Tonkeeper 的資產列表裡，可以在錢包的「代幣設定」中手動開啟顯示。

## 結果與注意事項

* 頁面跳轉到代幣詳情頁，並且能在 TON 區塊瀏覽器查到合約地址，即表示部署完成。
* 平臺服務費 5 TON，鏈上 Gas 另付；具體金額以錢包確認頁為準。
* 建立錢包是代幣管理員，可以修改名稱、簡稱、簡介和 Logo，也可以增發；確認不再修改後，可以放棄管理員許可權（平臺服務費 2 TON，另付 Gas，操作不可逆）。

## 常見問題

### Q: 錯誤提示 503 是什麼意思？

**A:** 網路連線不穩定，重新整理頁面後重試。

### Q: 為什麼我在 Tonkeeper 錢包裡沒有看到代幣？

**A:** 先確認錢包地址是否正確 —— TON 地址有多個版本，要切換到實際發幣用的那個地址；再看錢包的「代幣設定」裡有沒有把該代幣開啟顯示。

### Q: 發幣錢包需要準備多少 TON？

**A:** 平臺服務費 5 TON，鏈上 Gas 另付。錢包裡需要準備 5 TON 服務費，再留一點 Gas。

### Q: 代幣名稱、簡稱有字數限制嗎？

**A:** 按頁面提示填寫即可：全稱通常 1–3 個單詞，簡稱通常 3–5 個大寫字母。

### Q: 部署後還能改代幣資訊嗎？

**A:** 可以。建立錢包是代幣管理員，可以在「管理代幣」裡修改名稱、簡稱、簡介和 Logo，也可以增發；確認不再修改後，可以放棄管理員許可權（平臺服務費 2 TON，另付 Gas，操作不可逆）。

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
