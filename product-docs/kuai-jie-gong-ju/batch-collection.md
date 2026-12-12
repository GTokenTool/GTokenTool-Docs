---
description: 將多個錢包地址中的 BNB 或 BEP20 代幣，一鍵批次彙總到指定主地址，高效統一管理資產。
---

# 批次歸集

**GTokenTool**的 **批次歸集工具**是一款強大的資金整合利器，旨在實現多個錢包資產的一鍵快速彙總。該工具支援**專項資產歸集、多地址私鑰匯入、全自動化執行**等特點，能將分散資產瞬間集中。其優勢在於簡化資金管理，大幅提升整合效率且操作門檻極低。特別適用於擁有海量小號的 **Web3 投資者、空投專業戶及資管團隊**，是最佳化錢包矩陣、高效回收資金的必備神器。

## 影片教學

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## 準備事項

* 準備要歸集的來源錢包私鑰，一行一個。
* 準備收款地址和要歸集的資產。
* 每個來源錢包留少量原生幣付 Gas。

## 操作步驟

### 1. 填寫歸集設定

開啟 [批次歸集](https://gtokentool.com/collection?chainId=56)，代幣地址留空就是歸集原生幣；填「歸集到」的目標地址，「每個錢包轉多少」留空表示留夠 Gas 後全部轉走。

<figure><img src="../.gitbook/assets/batch2-col-settings.png" alt=""><figcaption><p>代幣地址、歸集目標與每個錢包的數量</p></figcaption></figure>

### 2. 匯入來源錢包

每個錢包一行私鑰，或逗號/空格分隔。私鑰只在頁面記憶體裡用於本地簽名，不上傳、不落盤；匯入後會列出識別到的錢包和餘額。

<figure><img src="../.gitbook/assets/batch2-col-wallets.png" alt=""><figcaption><p>匯入後顯示識別到的錢包與餘額</p></figcaption></figure>

### 3. 開始歸集並在錢包確認

核對目標地址和錢包數量，點「開始歸集」；每個錢包自己付 Gas，餘額不夠的會被跳過並說明原因。

<figure><img src="../.gitbook/assets/batch2-col-submit.png" alt=""><figcaption><p>核對後開始歸集</p></figcaption></figure>

## 結果與注意事項

* 工具會把多個來源錢包的資產集中到一個收款地址。
* 私鑰只在本地簽名；請使用歸集專用的小號，不要用長期資產錢包。
* 歸集前先小額試跑，確認資產和地址無誤。

## 常見問題

### Q: 批次歸集支援哪些資產？

**A:** 支援歸集 BSC 鏈上的 BNB，以及任意 BEP20 標準代幣，單次只能選擇一種資產進行歸集。

### Q: 地址填錯了資產能找回嗎？

**A:** 鏈上交易不可逆，地址一旦提交上鍊無法撤回或篡改，使用前務必仔細核對接收地址。

### Q: 手續費是多少？

**A:** EVM 站（BNB Chain、Ethereum、Base 等）的批次歸集目前不收平臺服務費，只付每個錢包的鏈上 Gas，所以每個錢包要留一點原生幣，否則交易會失敗。Solana、TON、Sui、Tron 站點的歸集按各自標準收費，見 [服務費用](../fu-wu-fei-yong.md)。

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

