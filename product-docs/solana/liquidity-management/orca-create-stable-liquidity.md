---
description: 在統一建立流動性頁選擇 Orca；平臺服務費 0.08 SOL/池。
---

# Orca 建立穩定池教程

GTokenTool 的**建立流動性池**工具把多平臺建池收進同一頁面：連線錢包後在頂部選擇平臺「**Orca**」，填寫代幣對與數量（或價格），簽名即可上鍊。現網入口統一為 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)，本篇只講解 **Orca** 流程。 平臺服務費為 **0.08 SOL / 池**（建池時收取一次）。鏈上另計交易平臺建池費/賬戶租金：以 CreatePool 頁面該選項下的說明為準（不同池型鏈上成本不同）。 **Orca** 穩定池。建立後可在 Orca 前端檢視；被聚合器收錄後可路由交易。

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），並連線 **Solana Mainnet**。
2. 錢包預留平臺服務費 **0.08 SOL / 池**，以及下文所述的鏈上建池費用；另留少量 SOL 付網路費。
3. 準備好要加池的**目標代幣**（同質化 SPL 或 Token-2022；NFT 不可建池）與報價代幣餘額。
4. 預留平臺 **0.08 SOL** + 頁面提示的 Orca 側賬戶/建池費用 + 網路費（以提交前顯示為準）。
5. 網路暢通（必要時使用 VPN/加速器）。

## 操作步驟

### 1. 開啟建立流動性頁面並連線錢包

開啟頁面：[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

右上角確認語言為中文、網路為 **Solana Mainnet**，點選「Connect」連線持有代幣的錢包。

<figure><img src="../../.gitbook/assets/liq-12-createpool-orca.png" alt="CreatePool Orca 空態"><figcaption><p>建立流動性池 · Orca（費用：每次建池 0.08 SOL）</p></figcaption></figure>

### 2. 選擇平臺頁籤「Orca」

在頁面頂部的池型別選項中點選平臺 **Orca**（現網晶片文案為 Orca，不是「Orca 穩定池」；表單說明裡仍可能出現「穩定池」字樣）。不同平臺對應不同 DEX / 池合約，倉位互不通用。

按集中/穩定池表單填寫初始價格與存入數量，簽名前核對。

### 3. 選擇代幣對並填寫引數

* **初始價格**：按頁面定義填寫
* **存入數量**：按頁面要求
* **其他池引數**：以現網表單標籤為準

### 4. 核對費用後點擊建立並簽名

頁面費用行會顯示平臺服務費（**0.08 SOL / 池**）。確認初始價格與數量無誤後，點選建立/確認按鈕，在錢包中籤名。

{% hint style="warning" %}
建池會立刻形成可交易池。首次請只用可承受損失的資金；Token-2022 若帶有平臺不支援的擴充套件，頁面會在簽名前攔截。
{% endhint %}

\### 5. 儲存池子資訊

建立成功後儲存**池子地址**與交易簽名，確認錢包已收到 LP 代幣或倉位 NFT，再考慮追加流動性或鎖倉/燃燒。

## 結果與注意事項

* 平臺服務費 **0.08 SOL** / 池，另付鏈上建池費與網路費。
* 建池不是永久鎖倉：之後可用[移除流動性](remove-liquidity.md)撤出；若要證明「撤不走」，請用[燃燒流動性](burn-liquidity.md)或[建立鎖](../lock/create-lock.md)。
* 在 A 平臺建立的倉位，不能在 B 平臺入口裡查到。

## 常見問題

### Q: 建立流動性池需要多少費用？

**A:** 平臺按 **0.08 SOL / 池** 收取一次服務費。另加所選 DEX 的鏈上建池費/租金與網路費，詳見本頁「準備事項」與現網說明。

### Q: 支援 Token-2022 嗎？

**A:** 支援同質化 SPL 與 Token-2022，但各交易平臺只接受白名單擴充套件；不支援的擴充套件會在建池前被拒絕。NFT（精度 0、總量 1）不能建池。

### Q: 需要先建立 OpenBook 市場 ID 嗎？

**A:** 選 **AMM V4** 時由建池流程自動建立，無需先填 Market ID。CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca 不使用 OpenBook 市場。

### Q: 建池會永久鎖住代幣嗎？

**A:** 不會。你會得到 LP 或倉位 NFT，之後可以移除流動性。只有燃燒 LP 或使用鎖倉工具才會限制取回。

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
