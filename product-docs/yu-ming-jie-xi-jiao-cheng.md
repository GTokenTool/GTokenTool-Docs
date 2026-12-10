---
description: 在 GoDaddy 購買域名並解析到 IDO 站點
---

# 域名解析教程

這篇分兩部分：先在 GoDaddy 購買域名，再把域名解析到 GTokenTool 的 IDO 站點，最後在 IDO 控制台繫結域名。

## 準備事項

1. 一個 GoDaddy 賬號和可用的付款方式。
2. 已經建立好的 IDO 專案（控制台裡能開啟「域名設定」）。
3. 想好的域名，例如 `你的品牌.com`。

## 一、在 GoDaddy 購買域名

### 1. 開啟 GoDaddy 官網，註冊賬號

[點選進入 GoDaddy 官網](https://www.godaddy.com/)

### 2. 拉到最底部，選擇付款方式

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>選擇付款方式</p></figcaption></figure>

### 3. 選擇想要的域名，加入購物車

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>選擇域名</p></figcaption></figure>

### 4. 點選繼續，進入購物車

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>進入購物車</p></figcaption></figure>

### 5. 點選「我已準備好支付」

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>準備支付</p></figcaption></figure>

### 6. 完成付款

按頁面提示完成付款，域名會出現在「我的產品」裡。

## 二、把域名解析到 IDO 站點

### 1. 開啟「我的產品」頁面

[點選進入我的產品頁面](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>我的產品</p></figcaption></figure>

### 2. 選擇剛購買的域名，點選 DNS

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>進入 DNS 設定</p></figcaption></figure>

### 3. 點選「新增新記錄」

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>新增新記錄</p></figcaption></figure>

### 4. 按圖填寫記錄，點選儲存

* 型別：`CNAME`
* 姓名：`ido`
* 值：`dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>填寫 CNAME 記錄</p></figcaption></figure>

### 5. 在 IDO 控制台繫結域名

開啟 IDO 控制台的「域名設定」，輸入 `ido.你的域名`（例如 `ido.example.com`），點選確認。

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>控制台繫結域名</p></figcaption></figure>

### 6. 等待解析生效

新買的域名可能需要約 1 小時生效，一般 10 分鐘左右。生效後開啟 `ido.你的域名` 就能訪問 IDO 站點。

## 結果與注意事項

* 解析記錄型別用 `CNAME`，不要填成 A 記錄；值固定是 `dns.gtokentool.com`。
* 記錄名只填 `ido`，不要帶域名字尾；控制台繫結的是完整地址 `ido.你的域名`。
* 新域名解析需要時間，10 分鐘到 1 小時都正常；期間打不開不用反覆改記錄。
* 超過 1 小時仍打不開，先檢查 CNAME 是否儲存成功，再到官方 Telegram 社群反饋。

## 常見問題

### Q: 域名解析多久生效？

**A:** 一般 10 分鐘左右，新域名最長可能需要 1 小時。

### Q: CNAME 的值填什麼？

**A:** 固定填 `dns.gtokentool.com`；記錄名填 `ido`。

### Q: 為什麼繫結後還是打不開？

**A:** 先等 DNS 生效，再確認控制台裡繫結的是 `ido.你的域名`，以及 CNAME 記錄沒有被其他記錄覆蓋。

## 連線 GTokenTool

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
