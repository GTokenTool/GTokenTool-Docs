---
description: 在 Raydium 標準/CPMM 等官方介面加撤池的輔助說明，並對照 GTokenTool CreatePool。
---

# Raydium V3新增流動性 移除流動性教程

「Raydium V3」在社群文件裡常指\*\*無需自建 OpenBook、費用更低的標準池（CPMM 等）\*\*路徑。具體按鈕文案以 Raydium 官網當前 UI 為準；在 GTokenTool 上對應 CreatePool 的 **CPMM**（以及 CLMM 等）選項。

## 影片教程

{% embed url="https://youtu.be/AEkgk44asBI" %}

## 準備事項

1. Solana 錢包；代幣按 Raydium 要求處理凍結/鑄幣許可權（常見需放棄凍結）。
2. 預留建池費（官方 CPMM 常見約 **0.2 SOL** 量級）與網路費；GTokenTool 另收平臺 **0.08 SOL / 池**。
3. 瞭解：部分第三方狙擊/看板工具對 CPMM/CLMM 支援不完整。

## 操作步驟

### 推薦：GTokenTool

1. 開啟 [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)。
2. 選擇 **CPMM**（標準恆定乘積）或 **CLMM**。
3. 填寫代幣對與數量/價格 → 簽名。詳見 [Raydium CPMM 教程](../liquidity-management/raydium-cpmm-create-liquidity.md)、[CLMM 教程](../liquidity-management/raydium-clmm-create-liquidity.md)。

### 官方介面加池（輔助）

1. 開啟 [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/)（或官網導航中的流動性入口），連線錢包。可點選右上角設定切換語言：

<figure><img src="../../.gitbook/assets/image (327).png" alt=""><figcaption></figcaption></figure>

2. 選擇建立 → 標準 AMM / CPMM（集中流動性請選 CLMM，操作更復雜）。

<figure><img src="../../.gitbook/assets/image (317).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (318).png" alt=""><figcaption></figcaption></figure>

3. 填寫代幣數量、報價數量、開盤時間與初始價格 → 初始化並錢包確認。

<figure><img src="../../.gitbook/assets/image (319).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (320).png" alt=""><figcaption></figcaption></figure>

關於開盤時間，Raydium 通常提供 UTC 與本地時區對照：

<figure><img src="../../.gitbook/assets/image (321).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (322).png" alt=""><figcaption></figcaption></figure>

4. 儲存成功提示中的池子資訊。

<figure><img src="../../.gitbook/assets/image (323).png" alt=""><figcaption></figcaption></figure>

### 移除流動性

* 官方：在 Portfolio / 我的倉位中找到標準池，按比例移除。

<figure><img src="../../.gitbook/assets/image (324).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* 或使用 GTokenTool [移除流動性](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)。

若設定了未來開盤時間，開盤前可能看不到倉位。

## 常見問題

### Q: V3/CPMM 相對舊 V2 的優點？

**A:** 一般不必手建 Market ID，創池成本更低，更易支援 Token-2022。缺點是部分舊工具鏈可能未適配。

### Q: 沒有關閉凍結許可權？

**A:** 到 [代幣管理](https://sol.gtokentool.com/zh-CN/Token/management) 放棄凍結後再試；仍失敗可清快取或換網路重試。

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
