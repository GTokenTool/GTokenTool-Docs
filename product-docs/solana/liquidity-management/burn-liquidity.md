---
description: 銷燬 Raydium / PumpSwap / Meteora 等池的 LP 或倉位 NFT，永久放棄撤池權益；服務費 0.01 SOL。
---

# Solana燃燒流動性池教程

GTokenTool 的**燃燒流動性**工具用於在支援的池中銷燬 LP 代幣或倉位 NFT，永久移除對應流動性權益。池子儲備仍留在池內供交易，但被銷燬的份額之後無法再撤出。

平臺服務費為 **0.01 SOL**（頁面：`費用 0.01 SOL`）。另付 Solana 網路費。

支援池型別：**Raydium AMM V4、CPMM、CLMM、PumpSwap、Meteora DAMM V2**。

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），且錢包內持有要燃燒的 LP / 倉位。
2. 預留 **0.01 SOL** 服務費 + 網路費。
3. 知道當初加池使用的**池型別**與**報價代幣**（SOL / USDT / USDC）。
4. 確認你真的要永久放棄撤池——操作不可撤銷。

## 操作步驟

### 1. 開啟燃燒流動性頁面並連線錢包

開啟頁面：[https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

確認中文與 **Solana Mainnet**，點選「Connect」。

<figure><img src="../../.gitbook/assets/liq-03-burn-form.png" alt="燃燒流動性空態表單"><figcaption><p>燃燒流動性（未連線 / 費用 0.01 SOL）</p></figcaption></figure>

### 2. 填寫代幣並選擇報價幣與池型別

* 輸入**代幣合約**（也可輸入 LP 或池地址，頁面支援自動識別）。
* 選擇報價代幣：**SOL / USDT / USDC**。
* 選擇池型別：**V4 / CP / CL / PS / D2**（須與加池時一致）。

### 3. 核對倉位詳情

匹配成功後會顯示池子 ID、LP 相關資訊與你的餘額。若提示無倉位，請檢查型別與報價幣是否選錯。

### 4. 設定燃燒數量並確認

* AMM V4 / CPMM / PumpSwap：可輸入不超過餘額的 LP 數量，或用 **25% / 50% / 75% / 100%** 快捷鍵。
* CLMM / DAMM V2：倉位為 NFT，按**整倉**燃燒，不提供部分數量框。

確認費用 **0.01 SOL** 後提交，在錢包簽名。

{% hint style="danger" %}
燃燒不可撤銷：LP 被銷燬或倉位 NFT 轉入銷燬地址後，對應流動性無法再取回，也不再享有手續費收益。
{% endhint %}

## 結果與注意事項

* 燃燒≠撤池：儲備留在池中，市場價格曲線不變；消失的是你的 LP 權益。
* 若只是想取回代幣，請用[移除流動性](remove-liquidity.md)，不要燃燒。

## 常見問題

### Q: 燃燒和移除有什麼區別？

**A:** 移除會把 SOL/代幣按比例退回錢包；燃燒銷燬 LP 權益且不退本金，用於證明流動性「撤不走」。

### Q: 可以只燃燒一部分嗎？

**A:** 可替代 LP 池可以；CLMM / DAMM V2 只能整倉。

### Q: 費用多少？

**A:** 每次 **0.01 SOL** 服務費 + 網路費。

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
