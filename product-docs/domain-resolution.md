---
description: 在 GoDaddy 購買域名，並以 CNAME 指向 GTokenTool。
icon: globe
---

# 域名解析教學

## 在 GoDaddy 購買域名

### 1. 打開 GoDaddy 並註冊帳號

[前往 GoDaddy](https://www.godaddy.com/zh)

![GoDaddy 繁體中文首頁與域名搜尋](.gitbook/assets/domain-godaddy-home-zh-TW.png)

GoDaddy 首頁（台灣 - 繁體中文）。導覽含網域、網站、電子郵件、主機服務等。搜尋框：「輸入您想要的網域」。按鈕：「搜尋網域」。右上有「登入」。

### 2. 查看首頁頁腳（語言與法律連結）

目前公開首頁的頁腳顯示語言／貨幣切換與法律連結。**公開頁腳（以及未登入購物車）上看不到付款方式圖示**——請勿再往下找已不存在的支付圖示。

![GoDaddy 首頁頁腳（繁體中文）](.gitbook/assets/domain-godaddy-footer-zh-TW.png)

首頁頁腳（繁體中文）：「台灣 - 繁體中文」、USD $、法律、隱私權政策、Cookie、「請勿販售我的個人資訊」。此公開頁腳沒有付款方式圖示。

### 3. 搜尋想要的域名

在搜尋框輸入要查的名稱。下方範例僅為教學用的假域名。

![GoDaddy 域名搜尋結果（繁體中文）](.gitbook/assets/domain-godaddy-search-zh-TW.png)

網域名稱搜尋（繁體中文）。分頁含結果、歷程記錄、我的最愛、精品網域。結果可看到「搜尋網域」與加入／取得類按鈕。畫面上的價格以 GoDaddy 現網為準。

### 4. 打開購物車

選定域名後打開購物車。未登入也可看公開購物車；**請停在結帳付款之前**。

![GoDaddy 購物車（英文介面）](.gitbook/assets/domain-godaddy-cart-en.png)

公開購物車截圖為英文（Your Cart、Ready for Checkout）。未開啟付款表單或信用卡欄位；購物車上同樣沒有付款方式圖示。

### 5. 在 GoDaddy 完成付款

準備好後於 GoDaddy 繼續結帳並付款。本教學不示範刷卡或完成購買。

## 將域名指向 GTokenTool

### 1. 「我的產品」與 DNS 需登入

開啟 [我的產品](https://account.godaddy.com/products?go_redirect=disabled) 若未登入會進入 GoDaddy 登入頁。**「我的產品」、DNS 編輯器、新增 CNAME、儲存紀錄，沒有 GoDaddy 帳號就無法截圖展示。** 請勿虛構這些畫面。

![GoDaddy 登入牆（我的產品）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（英文登入頁）。此圖僅確認登入牆——未進入 DNS 介面。

請自行登入後：開啟 **My Products／我的產品** → 選擇域名 → 開啟 **DNS** → **Add New Record／新增紀錄**。

### 2. 新增 CNAME（登入後）

在 DNS 頁（需登入）：

* **類型 Type：** CNAME
* **名稱 Name：** `ido`
* **值／指向：** `dns.gtokentool.com`
* 儲存紀錄。

### 3. GTokenTool 控制台 — 域名設定

在 GTokenTool 控制台開啟域名設定，輸入 `ido.你的域名` 後確認。**該控制台步驟同樣需要產品站登入／錢包**，因此沒有公開截圖。

### 4. 解析完成

剛購買的域名可能約需一小時生效（常見約 10 分鐘）。生效後開啟 `ido.你的域名` 即可造訪 IDO 站。若超過一小時仍未成功，請聯繫客服。

## 連接 GTokenTool

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[查看 GitBook 文件](https://docs.gtokentool.com/tw)
* **開源程式碼**：[前往 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教學**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責聲明**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊僅供參考，GTokenTool 對本平台上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
