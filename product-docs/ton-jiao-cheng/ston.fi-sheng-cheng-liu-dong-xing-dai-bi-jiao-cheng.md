---
description: 在 STON.fi 為 TON 代幣新增流動性，生成 LP Token 的完整步驟。
---

# STON.fi生成流動性代幣教程

STON.fi 是 TON 上主要的 AMM 去中心化交易所之一，支援用 TON 和任意 Jetton 建池、新增和移除流動性。新增流動性後你會拿到 LP Token，代表你在池子中的份額；交易產生的手續費會體現在 LP Token 的價值裡。

本教程按「連線錢包 → 選擇代幣 → 輸入數量 → 確認」的順序，說明在 STON.fi 新增流動性、生成 LP Token 的完整流程。

## 準備事項

1. TON 錢包：Tonkeeper（[安裝教程](https://docs.gtokentool.com/tw/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）、OpenMask 或 MyTonWallet。
2. 主網 TON 用於支付 Gas，建議至少準備 5–10 TON。
3. 計劃提供流動性的代幣對，兩邊價值大致相等。
4. 確認代幣合約地址和數量；建池連同 Gas 通常需要額外支出約 1.7 TON，錢包裡至少 2.7 TON 才能發起交易。
5. 安全提示：從官方渠道下載錢包，先用小額測試，再操作大額資金；助記詞離線儲存。

## 操作步驟

### 1. 連線錢包

開啟 STON.fi 的官網：[https://app.ston.fi/pools](https://app.ston.fi/pools) ，點選右上角`Connect Wallet`，連線錢包。

<figure><img src="../.gitbook/assets/1 (37).png" alt=""><figcaption></figcaption></figure>

彈出一列錢包讓你選擇，選擇這個Tonkeeper錢包，然後會彈出錢包外掛，點選連線錢包。

<figure><img src="../.gitbook/assets/2 (32).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (28).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. 生成流動性

點選頁面的`Add liquidity`，並選擇你要加池的代幣。

<figure><img src="../.gitbook/assets/5 (22).png" alt=""><figcaption></figcaption></figure>

輸入代幣合約地址，並且確定要新增的代幣數量。

<figure><img src="../.gitbook/assets/6 (21).png" alt=""><figcaption></figcaption></figure>

### 3. 確認交易

確認無誤後，點選`Confirm`，會彈出錢包，在錢包裡確認即可。

## 結果與注意事項

* 錢包確認後，池子頁面能看到對應的 LP Token，即表示流動性新增成功。
* 建池連同 Gas 通常需要額外支出約 1.7 TON；錢包裡至少 2.7 TON 才能發起交易。
* LP Token 的價值會隨池中資產比例變化，這是 AMM 池的正常現象，包含無常損失因素；手續費收益體現在 LP Token 的價值增長裡，STON.fi 不單獨顯示。
* 如果你不想單獨到 STON.fi 操作，GTokenTool TON 站也提供流動性工具，平臺服務費 2 TON/次，鏈上 Gas 另付：[建立流動性](https://ton.gtokentool.com/fluidity/create) · [新增流動性](https://ton.gtokentool.com/fluidity/add) · [移除流動性](https://ton.gtokentool.com/fluidity/remove) · [銷燬流動性](https://ton.gtokentool.com/fluidity/burn)

## 常見問題

### Q: STON 上面沒有代幣頭像怎麼辦？

**A:** 需要在 STON 完成申請，且池子內有超過 1 萬 U 的流動性，才能進入 STON 的預設列表並獲得頭像。申請連結：[https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### Q: 建立流動性的時候提示餘額不夠？

**A:** 在 STON 建立池子，連同 Gas，需要額外支出約 1.7 個 TON，錢包裡至少 2.7 TON 才能發起交易。

### Q: 在 STON 上面交易需要支付費用嗎？

**A:** 每筆交易需要支出 0.3% 的費用，其中 0.2% 用於增加資金池規模、支付給流動性提供者，0.1% 支付給 STON.fi 協議。

### Q: 為什麼我的 LP Token 價值在變化？

**A:** 這是 AMM 池的正常現象，價值隨池中資產比例變化而變化，包含無常損失因素。

### Q: 新增流動性後為什麼看不到收益？

**A:** 收益通過 LP Token 本身價值增長體現，STON.fi 不單獨顯示手續費收益。

### Q: 最小流動性新增量是多少？

**A:** 理論上無最低限制，但 Gas 費佔比過高時不經濟，建議至少價值 10 TON 以上。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
