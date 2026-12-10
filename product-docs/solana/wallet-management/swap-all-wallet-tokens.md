---
description: 一鍵將錢包內選中的代幣賣出為 SOL；服務費按成交收到的 SOL 收取 1%。
---

# Solana一鍵清倉教程

GTokenTool 的**一鍵清倉**工具用於掃描錢包持倉，勾選後把代幣賣出為 SOL。支援**錢包**（當前連線）與**私鑰**兩種來源，並可用「自動勾選 ≥ $」按美元價值批次勾選。

平臺服務費：按每筆成交收到的 SOL 收取 **1%**，隨交易劃轉；**兌換失敗不收費**。原生 SOL 留在原錢包；支援 SPL 與 Token-2022。清倉**不會**自動關閉空代幣賬戶（每個約 0.00204 SOL 租金，需另行[租金回收](rent-withdrawal.md)）。

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），或待清倉錢包的私鑰。
2. 錢包留有足夠 SOL 支付網路費與服務費。
3. 確認要賣出的代幣有流動性；無流動性可能導致兌換失敗。
4. 網路選擇 **Solana Mainnet**。演示截圖可能顯示「Connect」而未真正連線，實際請連線並選主網。

## 操作步驟

### 1. 開啟一鍵清倉並選擇來源

開啟頁面：[https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

預設「錢包」模式：連線當前錢包後點「重新整理列表」。

<figure><img src="../../.gitbook/assets/06-swap-source.png" alt="一鍵清倉錢包模式"><figcaption><p>來源錢包：錢包 / 私鑰兩種模式</p></figcaption></figure>

若使用「私鑰」模式，按提示匯入私鑰（勿在不可信環境操作）。

<figure><img src="../../.gitbook/assets/06-swap-all-tokens-private-key-mode.png" alt="一鍵清倉私鑰模式"><figcaption><p>私鑰模式：匯入私鑰後再重新整理列表</p></figcaption></figure>

### 2. 勾選要賣出的代幣

列表顯示代幣簡稱、地址、價值與餘額。可手動勾選，或設定「自動勾選 ≥ $」後點「勾選」（演示值常見為 1，可按需改）。頁面會彙總已選代幣數、已選價值、錢包總價值等。

<figure><img src="../../.gitbook/assets/06-swap-list.png" alt="代幣列表與自動勾選"><figcaption><p>代幣列表、自動勾選閾值與彙總</p></figcaption></figure>

{% hint style="warning" %}
清倉即賣出，存在滑點與成交失敗可能。請確認列表無誤後再提交；大額建議先小額試一筆。
{% endhint %}

### 3. 確認並簽名

核對費用行（**費用: 1%**）後發起交易，在錢包中確認。失敗的兌換不收平臺服務費，但可能已產生網路費。

<figure><img src="../../.gitbook/assets/06-swap-submit.png" alt="確認與費用行"><figcaption><p>彙總與費用行：Connect 後簽名提交</p></figcaption></figure>

## 結果與注意事項

* 頁面顯示成功且 SOL 餘額增加，可在 [Solscan](https://solscan.io) 核對。
* 服務費為成交收到 SOL 的 1%。
* 空賬戶不會自動關閉；需要時請使用租金回收。

## 常見問題

### Q: 會強制賣出全部代幣嗎？

**A:** 不會。需勾選後才會賣出；可用價值閾值批次勾選。

### Q: 為什麼要留一些 SOL？

**A:** 支付網路費與 1% 服務費。餘額過低可能導致無法提交。

### Q: 列表是空的怎麼辦？

**A:** 點「重新整理列表」。仍為空可能是無持倉、節點延遲，或代幣暫不可交易。

### Q: 交易失敗會扣服務費嗎？

**A:** 兌換失敗不收平臺服務費；鏈上 Gas 仍可能產生。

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
