---
description: 本地生成帶自定義字首或字尾的 Solana 靚號錢包地址，不收取服務費。
---

# Solana靚號錢包生成教程

GTokenTool 的**靚號地址生成**工具在本地碰撞生成帶指定字首和/或字尾的 Solana 地址。可設定是否區分大小寫與執行緒數，適合品牌收款地址或高辨識度展示地址。

平臺服務費為**無**。字元集為 Base58（共 58 個字元），**不含** `0`、`O`、`I`、`l`。

## 影片教程

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## 準備事項

1. 一臺電腦（建議桌面瀏覽器；執行緒數越高，佔用算力越大）。
2. 可選：Solana 錢包（[幻影錢包 Phantom 安裝教程](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)），用於稍後匯入生成的私鑰。
3. 本工具**無需連線錢包**。網路選擇 **Solana Mainnet** 即可。
4. 字首/字尾建議控制在較短位數，位數越長耗時呈指數上升。

## 操作步驟

### 1. 開啟靚號生成頁面

開啟頁面：[https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

確認右上角為中文與 **Solana Mainnet**。

<figure><img src="../../.gitbook/assets/02-vanity-header.png" alt="靚號地址生成頁面"><figcaption><p>靚號地址生成（Base58，58 個字元）</p></figcaption></figure>

### 2. 填寫字首、字尾與選項

* **靚號字首** / **靚號字尾**：按需填寫；可只填其一，也可同時填寫（同時填寫時需前後綴都匹配）。
* **是否區分大小寫**：預設「否」；需要精確大小寫時切換為「是」。
* **執行緒數**：可選 1 / 4 / 8 / 16，預設 1。機器效能允許時可提高以加快碰撞。

<figure><img src="../../.gitbook/assets/02-vanity-pattern.png" alt="字首與字尾"><figcaption><p>填寫靚號字首與字尾</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-vanity-wallet-case-sensitive.png" alt="開啟區分大小寫"><figcaption><p>將「是否區分大小寫」設為「是」</p></figcaption></figure>

{% hint style="warning" %}
請勿使用 Base58 停用字元：`0`、`O`、`I`、`l`。自定義位數過長可能導致長時間無法命中。
{% endhint %}

### 3. 生成並儲存私鑰

點選「生成」，頁面會顯示已生成數量、速度、難度與預估時間。命中後**立即儲存私鑰**，再匯入 Phantom 等錢包。需要中止時點「停止」。

<figure><img src="../../.gitbook/assets/02-vanity-generate.png" alt="生成與停止"><figcaption><p>執行緒數與「生成 / 停止」</p></figcaption></figure>

{% hint style="danger" %}
私鑰等同資產控制權。請離線備份，勿截圖發到聊天軟體；丟失無法找回。靚號地址更顯眼，更需嚴保管。
{% endhint %}

## 結果與注意事項

* 命中後出現目標地址與私鑰，即表示生成成功。
* 服務費為無；匯入錢包後的鏈上操作仍需自備 SOL。
* 底層安全與普通錢包相同，但靚號更易成為釣魚/社工目標。

## 常見問題

### Q: 靚號和普通錢包安全一樣嗎？

**A:** 加密演算法相同。靚號更顯眼，請更嚴格保管私鑰。

### Q: 收費嗎？

**A:** GTokenTool 本地生成不收取服務費。警惕「秒出靚號」類代生成騙局。

### Q: 可以自定義任意字元嗎？

**A:** 不可以。須符合 Base58，且不能使用 `0`、`O`、`I`、`l`。

### Q: 私鑰丟了能找回嗎？

**A:** 不能。無中心化服務儲存你的私鑰，丟失即永久丟失。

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
