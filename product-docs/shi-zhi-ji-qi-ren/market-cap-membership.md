---
description: 市值會員：在 BNB Chain 開通，開通後市值機器人在各鏈額度更高、費更低
---

# 市值會員（僅 BNB）

市值會員的狀態記錄在 BNB Chain 鏈上：換裝置、換瀏覽器都跟著錢包走。開通之後，[市值機器人](market-cap-robot.md)的額度更高、單筆服務費更低，使用公用節點時不再按筆收費。

這一頁只處理開通與查詢，機器人本身在「市值機器人」頁。會員只能在 BNB Chain 開通，費用由當前連線的錢包直接支付給合約，不經過任何後端。

## 準備事項

1. 一個瀏覽器錢包：MetaMask 或任意 EVM 錢包，並切到 BNB Chain。安裝步驟見 [小狐狸錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 開通費用：價格從合約即時讀取，當前月卡會員 0.6 BNB（以頁面顯示為準），由當前連線的錢包支付。
3. 要開通的地址：預設當前錢包，也可以填別人的地址幫對方開通。
4. 推薦人地址（選填）：填寫有效的推薦人地址，開通後雙方各獲得 20% 的時間獎勵；也可以直接用邀請連結。

## 操作步驟

### 1. 連線錢包並確認在 BNB Chain

開啟 [市值會員](https://www.gtokentool.com/bot?chainId=56)，在 BNB Chain 下連線錢包。頁面會顯示「到期時間」和「交易狀態」，錢包地址預設填入當前錢包。

<figure><img src="../.gitbook/assets/vip-form-2026-12.png" alt=""><figcaption><p>連線錢包後填寫要開通的地址</p></figcaption></figure>

### 2. 選擇開通型別

在「開通型別」裡選擇月卡會員，右側「收費價格」會從合約即時讀出本次費用。

<figure><img src="../.gitbook/assets/vip-type-2026-12.png" alt=""><figcaption><p>選擇開通型別，價格即時讀取</p></figcaption></figure>

### 3. 可選：填推薦人或用邀請連結

填了有效的推薦人地址，開通後你和推薦人各得 20% 時間獎勵。頁面下方的「我的邀請連結」在你連線錢包後自動生成，把連結發出去，對方開啟後推薦人地址會自動填成你。

<figure><img src="../.gitbook/assets/vip-invite-2026-12.png" alt=""><figcaption><p>連線錢包後生成自己的邀請連結</p></figcaption></figure>

### 4. 核對價格並開通

確認錢包地址和價格無誤，點「開通會員」，在錢包裡簽名並支付。開通後可以用「查詢會員到期時間」檢視到期時間，頁面下方會顯示下級地址與各自的到期時間。

## 結果與注意事項

* 會員狀態記在 BNB Chain 鏈上，換裝置、換瀏覽器都能讀到。
* 開通只在 BNB Chain 做；開通後市值機器人在其他 EVM 鏈也能用公用節點、不按筆收費。
* 費用由當前連線的錢包支付，填別人的地址就是幫對方開通。
* 推薦獎勵是雙方各 20% 時間獎勵，推薦人地址要填有效地址。
* 這一頁只負責開通和查詢，機器人執行去 [市值機器人](market-cap-robot.md)。

## 常見問題

### Q: 不開會員能用機器人嗎？

**A:** 能跑，但額度更低、每筆服務費更高。會員主要買的是額度和更低的單筆成本。

### Q: 會員狀態記在哪？

**A:** 記在 BNB Chain 鏈上；機器人讀會員資訊時也只讀 BNB Chain。

### Q: 換了瀏覽器還要重新開通嗎？

**A:** 不用。會員在鏈上，連線同一個錢包就能讀到，跟瀏覽器無關。

### Q: 能給別人開通嗎？

**A:** 可以。錢包地址填對方的，費用仍由當前連線的錢包支付。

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
