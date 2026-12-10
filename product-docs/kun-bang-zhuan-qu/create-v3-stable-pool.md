---
description: 用單幣在 PancakeSwap V3 建穩定幣交易對池子：選底池幣，填交易價格與加池數量，鏈上一步完成建池。
---

# 建立 V3 穩定池

GTokenTool 的 V3 穩定池只存入專案代幣，按你填的價格把流動性放到「專案幣 × 穩定幣」的一側窄區間裡。適配 PancakeSwap V3，費率檔固定 0.01%，適合穩定幣、同質化代幣等價格波動較小的資產。

穩定池只支援**標準代幣**；帶稅收或其他機制的代幣請走 V2 加池。

## 準備事項

1. 一臺電腦或者一部手機。
2. BSC 錢包（[小狐狸 MetaMask 安裝教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 要建池的專案代幣地址，且必須是標準代幣（無稅收/無轉賬機制）。
4. 錢包裡準備：專案代幣 + 0.02 BNB 手續費 + Gas。
5. 底池幣：USDT / USDC / DAI 等穩定幣，以頁面下拉為準。

## 操作步驟

### 1. 連線錢包並確認網路

進入 [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56)，點右上角「連線錢包」，選擇瀏覽器錢包（如 Injected / MetaMask）並切換到 **BNB Chain**。

連線成功後，右上角會顯示你的錢包地址。

<figure><img src="../.gitbook/assets/kunbang-stable-01.png" alt=""><figcaption><p>建立 V3 穩定池頁面</p></figcaption></figure>

<figure><img src="../.gitbook/assets/kunbang-stable-02.png" alt=""><figcaption><p>連線錢包：選擇瀏覽器錢包，並切換到 BNB Chain</p></figcaption></figure>

### 2. 選擇底池幣

「選擇交易所」固定為 **PancakeSwap V3**；在「選擇底池幣」裡選 USDT、USDC 或 DAI（以頁面下拉為準）。

底池幣就是池子另一側的穩定幣，後面填的價格都按這個幣計價。

<figure><img src="../.gitbook/assets/kunbang-stable-03a.png" alt=""><figcaption><p>選擇交易所和底池幣</p></figcaption></figure>

### 3. 輸入專案代幣地址

把專案代幣合約地址填進「代幣地址」。讀到合約後，下方會顯示「代幣簡稱 · 精度」和錢包餘額。

{% hint style="info" %}
穩定池只支援標準代幣。有稅收、轉賬扣費或其他機制的代幣，請建立 V2 流動性池，不要用穩定池。
{% endhint %}

<figure><img src="../.gitbook/assets/kunbang-stable-03c.png" alt=""><figcaption><p>輸入專案代幣地址，確認簡稱、精度和餘額</p></figcaption></figure>

### 4. 填寫交易價格和加池數量

* **交易價格**：`1 專案幣 = ? 底池幣`。例如填 1，就是 1 個專案幣 = 1 USDT。
* **加池數量**：要放進池子的專案幣數量；點「全部」會按當前餘額填入。

頁面按 0.01% 費率只把流動性放在專案幣這一側：專案幣是 token0 時區間開在現價之上，是 token1 時開在現價之下。填價格前先確認專案幣和底池幣的排序，避免把區間開反。

<figure><img src="../.gitbook/assets/kunbang-stable-03.png" alt=""><figcaption><p>選擇底池幣、填寫代幣地址、價格和加池數量</p></figcaption></figure>

### 5. 點選「立即加池」

確認「手續費 : 0.02 BNB」和加池數量後，點「立即加池」。

首次使用該代幣時需要先授權給建池路由，錢包會彈兩次確認：**授權**和**建池**。交易成功後頁面顯示「建池成功」和交易雜湊。

<figure><img src="../.gitbook/assets/kunbang-stable-04.png" alt=""><figcaption><p>建池成功：顯示交易雜湊</p></figcaption></figure>

## 結果與注意事項

* 建池成功後你會拿到 V3 倉位，價格落在你設定的窄區間內；專案幣和穩定幣的排序決定區間方向。
* 穩定池只支援標準代幣，帶稅收或其他機制的代幣請走 V2，不要強行建穩定池。
* 價格填錯會把區間開在現價另一側，需要撤池重來；提交前再核對一次方向和數量。
* 費率檔固定 0.01%；價格走出區間後停止賺手續費，只適合價格波動較小的資產。
* 平臺費 0.02 BNB，另加授權和建池的 Gas；頁面「手續費」一行會顯示當前費用。

## 常見問題

### Q: 什麼是 V3 單幣穩定池？

**A:** PancakeSwap V3 的集中流動性池，可以只存專案幣這一側，把流動性集中在穩定幣對的一個窄價格區間裡。資金利用率比 V2 高，滑點也更低。

### Q: 只能穩定幣用嗎？

**A:** 穩定池適合價格接近 1:1 的錨定資產交易對；波動大的代幣更適合 V2 或普通 V3 區間池。

### Q: 建池要兩種幣嗎？

**A:** 不需要。頁面只要求存入專案代幣，按你填的價格換算另一側；底池幣只作為計價和交易對。

### Q: 有稅收的代幣能建穩定池嗎？

**A:** 不能。穩定池只支援標準代幣；帶稅收或其他機制的代幣請建立 V2 流動性池。

### Q: 價格填 1 是什麼意思？

**A:** 表示 1 個專案幣 = 1 個底池幣。價格決定流動性區間的位置，填錯方向會導致區間開在現價的另一側，需要撤池重來。

### Q: 費用是多少？

**A:** 建池手續費 0.02 BNB，另加授權和建池的 Gas。頁面「手續費」一行會直接顯示當前費用。

## 連線 GTokenTool

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/GTokenTool/GTokenTool-Docs)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
