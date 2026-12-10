---
description: 從 Raydium / PumpSwap / Meteora 等直連池撤出流動性，服務費 0.005 SOL / 次。
---

# Solana移除流動性教程

GTokenTool 的**移除流動性**工具按「代幣合約 + 報價代幣 + 池型別」查詢你的直連倉位，簽名後把對應 SOL 與代幣撤回錢包。

平臺服務費為 **0.005 SOL / 次**（頁面：`費用 0.005 SOL`）。網路費另付。

支援：**Raydium AMM V4、CPMM、CLMM、PumpSwap、Meteora DAMM V2**。

## 準備事項

1. 持有該倉位的 Solana 錢包（[Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），網路 **Solana Mainnet**。
2. 預留 **0.005 SOL** + 網路費。
3. 加池時使用的池型別與報價幣（SOL / USDT / USDC）。

## 操作步驟

### 1. 開啟移除流動性頁面並連線錢包

開啟頁面：[https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/liq-04-remove-form.png" alt="移除流動性空態表單"><figcaption><p>Solana移除流動性（未連線 / 費用 0.005 SOL）</p></figcaption></figure>

### 2. 填寫代幣、報價幣與池型別

選擇與加池時一致的 **V4 / CP / CL / PS / D2**，輸入代幣合約與報價幣。工具只認型別一致的直連池。

### 3. 檢視倉位並設定移除數量

顯示池子 ID、LP 總量與你的 LP 餘額後：

* AMM / CPMM / PumpSwap：按 **LP 數量** 撤出，可用 25/50/75/100% 快捷鍵。
* CLMM / DAMM V2：按 **0–100%** 比例撤出；100% 會關閉 position NFT。

### 4. 簽名確認

確認費用 **0.005 SOL** 後簽名。撤出的資產回到當前連線錢包。頁面不提前給出精確到賬預估，以鏈上結算為準。

## 結果與注意事項

* 查不到倉位：多半是報價幣或池型別選錯，或倉位在別的 DEX。
* 若要永久放棄撤池，請改用[燃燒流動性](burn-liquidity.md)。
* PumpSwap 多倉位可改用[批次移除](batch-remove-liquidity.md)。

## 常見問題

### Q: 撤池前能看到拿回多少嗎？

**A:** 頁面展示池與 LP 資訊；實際數量按成交時池內比例結算。

### Q: 除了 0.005 SOL 還要付什麼？

**A:** Solana 網路費與優先費，由連線錢包支付。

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
