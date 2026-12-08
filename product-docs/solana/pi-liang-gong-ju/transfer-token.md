---
description: Solana 批量轉賬：一次簽名向多個地址發送 SOL 或 SPL 代幣。
icon: list
---

# Solana 批量轉賬教程

GTokenTool 的批量轉賬工具用於從**一個錢包**向多個地址發送 SOL 或 SPL 代幣：填寫代幣、貼上或上傳收款地址與數量，確認後按批簽名發送。適合空投、獎勵分發和多地址調配。

平台服務費為 **0.004 SOL / 筆**。SOL 每筆最多 **19** 個地址，SPL 代幣每筆最多 **8** 個地址；地址較多時會拆成多筆交易，需多次簽名。

## 影片教學

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## 準備事項

1. Solana 錢包 ([幻影錢包 Phantom 安裝教學](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. 要轉出的 SOL 或 SPL 代幣，以及收款地址列表。
3. 錢包裡留夠 SOL：除服務費外，還需覆蓋網路費；若收款地址是新地址，轉 SOL 時還會占用約 **0.001 SOL** 的帳戶租金。
4. 網路選擇 **Mainnet（Main）**。示範截圖可能顯示「Connect」而未真正連接，實際操作請連接錢包並選主網。

## 操作步驟

### 1. 打開批量轉賬並連接錢包

打開頁面：[https://sol.gtokentool.com/zh-TW/batchTool/batchTransfer](https://sol.gtokentool.com/zh-TW/batchTool/batchTransfer)

右上角選擇 **Solana Mainnet**，點擊「Connect」連接錢包。連接成功後可在確認區看到餘額等資訊。

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="批量轉賬表單（轉賬資產 / 收款地址 / 確認）"><figcaption><p>批量轉賬表單（轉賬資產 / 收款地址 / 確認）</p></figcaption></figure>

### 2. 選擇要轉出的資產

在「轉帳資產」中填寫代幣 Mint 地址；**留空則批次轉 SOL**。填寫後可看到對應餘額。支援 SPL Token-2022 手續費類代幣。

頁面會提示：新地址首次收到 SOL 需約 **0.001 SOL** 租金；向新地址轉 SOL 時建議金額大於 **0.002 SOL**，以免餘額過低不便後續使用。

### 3. 填寫收款地址與數量

在「接收地址」編輯區按行填寫，格式為：

```
地址,數量
```

也可只填地址，再點「自動填寫數量」統一補金額。支援：

* **上傳檔案**: 匯入地址或「地址,數量」列表
* **清空**: 清空當前編輯區
* **+ 隨機地址**: 產生示例用隨機地址（正式轉賬請換成真實收款地址）

系統會去重並顯示「錢包總數（去重後）」。右側「確定」區會彙總所需總量、餘額與地址數。

### 4. 自動填寫數量（可選）

點擊「自動填寫數量」，可選擇：

* **統一金額**: 所有地址使用同一數量
* **按範圍隨機**: 在最小 / 最大之間為每個地址隨機填數量

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="自動填寫金額：統一金額"><figcaption><p>自動填寫金額：統一金額</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="自動填寫金額：按範圍隨機"><figcaption><p>自動填寫金額：按範圍隨機</p></figcaption></figure>

### 5. 核對並發送交易

確認右側彙總無誤後，點擊「Connect」旁的發送按鈕（已連接時為發送交易）。錢包會彈出確認；按批簽名即可。

* SOL: 每筆最多 19 個地址
* SPL: 每筆最多 8 個地址

地址超過單筆上限時，需分多筆簽名。全部完成後，頁面會提示轉賬結果。

{% hint style="info" %}
私鑰與簽名均在前端完成，平台不會儲存你的私鑰。若仍不放心，可用金額較小的新錢包操作。
{% endhint %}

## 結果與注意事項

* 頁面提示成功，且可在 [Solscan](https://solscan.io) 用交易哈希或收款地址核對，即表示該批已上鏈。
* 費用與限額以頁面底部提示為準（目前為 0.004 SOL / 筆；SOL 19 地址、SPL 8 地址）。
* 新收款地址收 SOL 會占用租金；金額過小可能導致該地址幾乎無法再發起交易。

## 常見問題

### Q: 每個地址可以轉不同數量嗎？

**A:** 可以。按 `地址,數量` 逐行填寫，或用「按範圍隨機」自動填充不同數量。

### Q: 如何匯入收款地址？

**A:** 可手動貼上，也可上傳檔案。支援純地址列表，或「地址,數量」格式。

### Q: 地址和餘額都對，為什麼失敗？

**A:** 多為節點或網路抖動。可換節點、重新整理後重試；並確認 SOL 餘額夠付服務費與網路費。

## 聯繫 GTokenTool

* **Telegram**: [加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**: [關注最新動態](https://x.com/gtokentool)
* **Docs**: [查看 GitBook 文檔](https://docs.gtokentool.com/)
* **GitHub**: [訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責聲明**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平台上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
