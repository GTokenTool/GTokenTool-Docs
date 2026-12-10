---
description: 部署 ERC-721 NFT 集合：設定名稱、簡稱、描述、數量與封面，建立後可持續鑄造。
---

# 建立 NFT

建立 NFT 是在鏈上部署一個 ERC-721 集合。集合建立後可以持續向任意地址鑄造，名稱、簡稱、描述和封面之後都能在控制台修改。

這個頁面只負責建立集合，不帶付費發售和邀請返利。想做付費鑄造，請看 [NFT 發售](nft-sale.md)。



## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），錢包裡準備原生幣支付部署費與 Gas。
2. NFT 的名稱、簡稱和描述。
3. 一張封面圖。可以上傳圖片，也可以直接填 `ipfs://` 或 `https://` 連結。
4. 想好發行數量上限，頁面最多支援 7000 個。

## 操作步驟

### 1. 連線錢包並選擇網路

開啟 [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56)，連線錢包。當前網路必須已經部署 NFT 集合工廠，頁面會直接提示是否支援。

<figure><img src="../.gitbook/assets/mx-nft-form.png" alt=""><figcaption><p>填寫 NFT 集合資訊</p></figcaption></figure>

### 2. 填寫集合資訊

<figure><img src="../.gitbook/assets/mx-nft-form.png" alt=""><figcaption><p>填寫名稱、簡稱、數量、所有權地址與封面</p></figcaption></figure>

* **NFT名稱**：集合名稱，例如 `G Token Pass`。
* **NFT簡稱**：集合符號，例如 `GTP`。
* **NFT描述**：會寫進合約，可以留空。
* **NFT數量**：集合的最大發行數量，不能超過 7000。
* **所有權地址**：預設是當前錢包，也可以改成其他地址。
* **Logo Url**：上傳封面圖，或直接貼上圖片連結。

頁面會提前算出部署後的合約地址，建立前可以先核對。

### 3. 建立

核對部署費用後點 `建立 NFT`，在錢包裡支付費用和 Gas。建立成功後頁面會顯示 NFT 合約地址。

<figure><img src="../.gitbook/assets/mx2-nft-submit.png" alt=""><figcaption><p>核對部署費後點「建立 NFT」</p></figcaption></figure>

## 結果與注意事項

* 在 [我的 NFT](https://www.gtokentool.com/nft/mine?chainId=56) 可以看到自己建立過的全部集合，點「控制台」進入管理。
* 控制台裡可以修改名稱、封面，也可以繼續向任意地址鑄造。
* 如果要帶價格、限購和推薦返利，使用 [NFT 發售](nft-sale.md) 單獨部署一個發售合約。

## 常見問題

### Q: 建立 NFT 和 NFT 發售有什麼區別？

**A:** 建立 NFT 只部署一個集合，之後可以按需鑄造；NFT 發售部署的是帶價格、支付幣種、限購和邀請返利的發售合約，適合公開售賣。

### Q: 一個集合最多能發多少個 NFT？

**A:** 頁面限制最多 7000 個。

### Q: 支援哪些圖片格式？

**A:** 常見的 JPG、PNG、GIF、SVG 等圖片都可以；也可以直接填 `ipfs://` 或 `https://` 連結。

### Q: 建立後能改名稱和封面嗎？

**A:** 可以。集合建立後，名稱、簡稱、描述和封面都能在控制台裡修改。

### Q: 建立的 NFT 在哪個鏈上？

**A:** 就是你當前選擇的網路。切換網路後，建立的是另一條鏈上的合約。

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
