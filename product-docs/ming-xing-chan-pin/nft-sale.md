---
description: 部署帶付費鑄造與最多 8 級邀請返利的 NFT 發售合約，設定價格、支付幣種與單地址限額。
---

# NFT 發售

NFT 發售是在鏈上部署一個帶付費鑄造的合約：使用者按你設定的價格和支付幣種鑄造 NFT，推薦人按層級拿返利。價格、支付幣種、最大數量和單地址限額都在建立時設定，建立後能在控制台繼續調整。

如果只是想要一個可以持續鑄造的 NFT 集合，不需要價格和返利，用 [建立 NFT](nft-minting.md) 即可。



## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），錢包裡準備原生幣支付部署費與 Gas。
2. 發售名稱、簡稱和描述。
3. 一張 NFT 圖片，可以上傳或填 `ipfs://` / `https://` 連結。
4. 想好鑄造價格、支付幣種、最大鑄造數量和單地址上限。
5. 如果要開邀請返利，先規劃好最多 8 級的比例。

## 操作步驟

### 1. 連線錢包並選擇網路

開啟 [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56)，連線錢包。頁面會檢查當前網路是否部署了 NFT 發售工廠。

<figure><img src="../.gitbook/assets/mx-nft-sale-form.png" alt=""><figcaption><p>填寫 NFT 發售引數</p></figcaption></figure>

### 2. 填寫基礎資訊

<figure><img src="../.gitbook/assets/mx-nft-sale-form.png" alt=""><figcaption><p>填寫發售名稱、NFT 合約與支付幣種</p></figcaption></figure>

* **發售名稱**：例如 `G Token Pass`。
* **發售簡稱**：例如 `GTP`。
* **發售描述**：會展示在鑄造頁上。

### 3. 填展示素材

<figure><img src="../.gitbook/assets/mx2-sale-1.png" alt=""><figcaption><p>上傳封面與展示素材</p></figcaption></figure>

* **NFT圖片**：鑄造頁展示的圖片，可以上傳或貼上連結。
* **群連結**：Telegram 群連結，例如 `https://t.me/gtoken`，會展示給參與者。

### 4. 設定發售規則

<figure><img src="../.gitbook/assets/mx2-sale-2.png" alt=""><figcaption><p>設定價格、限購與時間</p></figcaption></figure>

* **鑄造價格**：使用者鑄造一個 NFT 要支付多少。
* **支付幣種**：可以選擇該鏈常用支付幣，也可以手動填 ERC-20 地址。
* **最大鑄造數量**：這一期最多發售多少個。
* **收款地址**：使用者支付的資金即時進入這裡，預設當前錢包。
* **單地址鑄造上限**：每個地址最多鑄造多少個；留空表示不限制。

### 5. 設定邀請返利（可選）

最多 8 級，每級按鑄造金額的百分比返給對應層級的推薦人。點 `新增一級` 可以繼續加，點右側 `✕` 刪除。

### 6. 核對費用並建立

頁面底部會顯示：

* **部署服務費**：按當前鏈計價，以頁面顯示為準。
* **平臺手續費**：按 NFT 銷售額收取 2%。

確認後點 `建立 NFT 發售`，在錢包裡支付費用和 Gas。建立成功後頁面會顯示發售合約地址。

<figure><img src="../.gitbook/assets/mx2-sale-submit.png" alt=""><figcaption><p>核對費用後建立發售</p></figcaption></figure>

## 結果與注意事項

* 在 [我的 NFT 發售](https://www.gtokentool.com/nft/sales?chainId=56) 可以看到自己建立過的全部發售合約，點「控制台」進入管理。
* 控制台裡可以修改鑄造價格、邀請返利、鑄造額度，也可以繼續鑄造。
* 把發售連結發給使用者，使用者即可按你設定的規則參與鑄造。

## 常見問題

### Q: NFT 發售和建立 NFT 有什麼區別？

**A:** 建立 NFT 只是部署一個集合；NFT 發售部署的是帶價格、支付幣種、限購和邀請返利的發售合約，適合公開售賣。

### Q: 可以用自己的代幣收款嗎？

**A:** 可以。支付幣種支援該鏈常用幣，也可以手動填任意 ERC-20 代幣地址。

### Q: 返利最多幾級？

**A:** 最多 8 級，每級按鑄造金額的百分比返給對應層級的推薦人。

### Q: 建立後還能改價格和限額嗎？

**A:** 可以。鑄造價格、邀請返利和鑄造額度都能在控制台裡繼續調整。

### Q: 平臺手續費怎麼收？

**A:** 按 NFT 銷售額收取 2%，在使用者鑄造付款時結算；部署時另外收一筆部署服務費。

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
