---
description: Solana 發幣與加池新手需要先搞清的池型別、許可權、內盤與一鍵發幣差異。
---

# Solana小白必備常識

做 Solana 代幣與流動性前，先分清池型別、許可權含義，以及「內盤」和「一鍵發幣」的差別，能少踩很多坑。

## 準備事項

1. 已安裝錢包（見[Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 錢包中有少量 SOL 用於網路費與工具服務費。
3. 明確自己要做：標準發幣 + 自建池，還是 Pump 等內盤玩法。

## 要點說明

### 常見池型別（Raydium 語境）

* **AMM / AMM V4（常被叫 V2 標準池）**：與 OpenBook 市場相關；GTokenTool CreatePool 選 AMM V4 時可自動建市場。傳統路徑對 Token-2022 支援弱。
* **CPMM**：較新的恆定乘積池，一般**不需要**自建 OpenBook，更適合 Token-2022。
* **CLMM**：集中流動性（類似 Uniswap V3 思路），可設價格區間，引數更復雜，也可做更「穩定」的做市區間。

在 GTokenTool 上這些入口都在 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)。

### 許可權分別做什麼

* **放棄更新許可權**：不能再改名稱、Logo 等後設資料。
* **放棄凍結許可權**：不能再凍結持有者代幣賬戶；許多 DEX 創池會要求已放棄凍結。
* **放棄增發許可權**：不能再鑄新幣，總量固定。

放棄後通常**不可恢復**，發幣前先規劃。

### 內盤 vs 一鍵發幣

| 型別             | 資金池                                                                               | 代幣歸屬            | 掌控權      |
| -------------- | --------------------------------------------------------------------------------- | --------------- | -------- |
| 內盤發幣（如 Pump 類） | 常由協議曲線/內盤機制處理                                                                     | 專案方未必一開始持有全部流通盤 | 機制約束多    |
| 一鍵發幣（SPL）      | 需自行 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) | 代幣一般先到你的錢包      | 許可權與加池更自主 |

### 加池一定要倒滿總量嗎？

不必。首次注入可以是總量的一部分，預留多少自行決定（不要超過錢包餘額與總量約束）。

### 池子會被買到 0 嗎？

恆定乘積下，池中代幣會隨買入變少、價格升高，理論上趨近 0 而不會「買光」。**不要**直接給池地址轉代幣充值，錯誤轉賬可能導致損失。

### 別人買幣的錢進誰錢包？

買入資金進入**池子儲備**，不是自動進專案方地址。專案方若要通過流動性變現，需按規則[移除流動性](../liquidity-management/remove-liquidity.md)（有 LP 且未燃燒/未鎖死的前提下）。

## 常見問題

### Q: 想防撤池該怎麼做？

**A:** 可[燃燒流動性](../liquidity-management/burn-liquidity.md)或[鎖 LP](../lock/create-lock.md)，二者含義不同：燃燒永久放棄權益，鎖倉是到期前不能動。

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
