---
description: 可同時從一個地址向多個接收者傳送代幣。支援匯入 CSV 檔案。在單筆交易中完成多次轉賬，節省高達 90% 的 Gas 費用。
---

# 批次傳送NFT

**GTokenTool**的 **批次傳送NFT工具**是一款高效的鏈上分發利器，旨在解決 NFT 大規模轉賬的繁瑣操作。該工具支援**多地址一鍵匯入、自動化批次執行、傳送狀態即時追蹤**等特點。其優勢在於大幅節省 Gas 費與操作時間，確保資產精準送達。特別適用於需進行空投營銷、社群激勵的 **NFT 專案方、數字藝術家及社群運營者**，是提升使用者互動與品牌推廣效率的高效能利器。

## 準備事項

* 連線錢包並確認網路，錢包裡準備原生幣付 Gas。
* 準備 NFT 合約地址。
* 整理接收地址和 tokenId，一行一條。
* 確認當前錢包持有這些 NFT。

## 操作步驟

### 1. 連線錢包並填寫 NFT 合約

開啟 [批次傳送 NFT](https://gtokentool.com/sendernft?chainId=56)，連線錢包，填入要傳送的 ERC-721 合約地址。

<figure><img src="../.gitbook/assets/batch2-nft-contract.png" alt=""><figcaption><p>填寫 NFT 合約地址</p></figcaption></figure>

### 2. 授權並填寫接收地址

先把該 NFT 合約的轉賬許可權授權給批次工具合約（只需一次），再按「接收地址,TokenID」逐行填寫，一批最多 200 條。

<figure><img src="../.gitbook/assets/batch2-nft-list.png" alt=""><figcaption><p>填寫接收地址與 TokenID</p></figcaption></figure>

### 3. 核對併發送

核對服務費後點發送，在錢包裡確認交易。

<figure><img src="../.gitbook/assets/batch2-nft-submit.png" alt=""><figcaption><p>核對後傳送</p></figcaption></figure>

## 結果與注意事項

* 批次傳送 NFT 不收平臺費，只付 Gas。
* 每個 tokenId 只能轉一次，地址和 tokenId 數量要對應。
* 傳送前先小額試跑，確認合約和 tokenId 無誤。

## 常見問題

### Q: 手續費怎麼算？

**A:** 免費使用，只需支付 Gas。

### Q: 轉錯能撤回嗎？

**A:** 鏈上交易不可撤回，核對後再發。

### Q: 傳送失敗會退回嗎？

**A:** 失敗 NFT 自動退回原錢包。

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/GTokenTool/GTokenTool-Docs)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
