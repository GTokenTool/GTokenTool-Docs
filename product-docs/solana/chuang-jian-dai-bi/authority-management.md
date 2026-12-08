---
description: 放棄 Solana 代幣的增發、凍結和後設資料更新許可權。放棄後無法恢復。
icon: lock
---

# Solana 權限管理（增發、凍結、棄權）

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana 權限管理（增發、凍結、棄權）" — id: rLpED6s5SIlyVgREgQAw, path: /solana/chuang-jian-dai-bi/authority-management

***

### description: 放棄 Solana 代幣的增發、凍結和後設資料更新許可權。放棄後無法恢復。

## Solana 權限管理（增發、凍結、棄權）

本教程說明如何透過 GTokenTool 放棄 Solana 代幣的三項許可權：增發、凍結和後設資料更新。放棄後，代幣的這幾項設定就固定下來，專案方也無法再改動，這是很多專案在上線交易或建立社群信任前會做的一步。

* **放棄增發許可權**：鎖定總供應量，之後無法再增發代幣。
* **放棄凍結許可權**：之後無法再凍結任何持有者的代幣。
* **放棄更新許可權**：鎖定代幣資訊（名稱、圖示等），之後無法再修改。

{% hint style="success" %}
在 GTokenTool 發行並上傳了 Logo 的代幣，會帶有這三項許可權；在其他平臺發行的代幣，可能只帶有兩項或一項。不論代幣在哪裡建立，都可以用 GTokenTool 放棄許可權。
{% endhint %}

### 影片教程

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

### 準備事項

1. 持有該代幣對應許可權的 Solana 錢包。只有當前持有許可權的錢包才能簽名放棄。
2. 錢包內準備足夠的 SOL 支付費用（頁面顯示服務費為 0.05 SOL）。
3. 要操作的代幣地址。

### 操作步驟

#### 1. 進入“放棄許可權”頁面並連線錢包

開啟許可權管理頁面：[https://sol.gtokentool.com/zh-TW/Token/management/actions/permission](https://sol.gtokentool.com/zh-TW/Token/management/actions/permission)

連線錢包，並在網路節點中選擇 **Main**（主網）。

<figure><img src="../../.gitbook/assets/tw-M0kPbE1KuEacJkqN6xj4-image.png" alt=""><figcaption><p>連線錢包並選擇主網</p></figcaption></figure>

#### 2. 輸入代幣地址並載入

在“代幣地址”中填入代幣地址並載入。頁面會顯示代幣資訊（名稱、代幣標準、總供應量），下方的“許可權控制”區域會列出放棄凍結許可權、放棄增發許可權、放棄更新許可權三項。

<figure><img src="../../.gitbook/assets/zh-TW-permission-02-form.png" alt=""><figcaption><p>輸入代幣資訊並載入</p></figcaption></figure>

#### 3. 判斷是否擁有對應許可權

如果某項許可權顯示為可操作的開關按鈕，說明當前錢包擁有這項許可權，可以放棄。

<figure><img src="../../.gitbook/assets/tw-aoPWbyv4IGKvXzeugBpA-image.png" alt=""><figcaption><p>許可權未放棄效果</p></figcaption></figure>

如果某項許可權顯示“已放棄”，說明當前錢包沒有這項許可權，無法操作。你只能對自己擁有的許可權進行操作。

<figure><img src="../../.gitbook/assets/tw-qjcEAfluNV9LS9esOWpr-image.png" alt=""><figcaption><p>已放棄效果</p></figcaption></figure>

#### 4. 選擇要放棄的許可權並確認

開啟要放棄的許可權對應的開關，然後點選確認按鈕（當前介面為“確認並簽名”），錢包會彈出交易確認。在錢包中確認後，頁面會提示操作成功。

<figure><img src="../../.gitbook/assets/tw-nCSb720Fw5Yvse9AILJZ-image.png" alt=""><figcaption><p>錢包確認</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/tw-U4USZ0Hns7RtALrYUgF6-image.png" alt=""><figcaption><p>操作提示成功</p></figcaption></figure>

{% hint style="warning" %}
需要至少開啟一項許可權開關，確認按鈕才能點選。
{% endhint %}

### 結果與注意事項

* 頁面提示操作成功後，重新載入代幣，對應許可權會顯示為“已放棄”。
* 放棄許可權永久生效，無法撤銷。操作前請確認沒有選錯。
* 放棄許可權不影響代幣的正常交易和轉賬。

### 常見問題

#### Q: 放棄代幣許可權後還能恢復嗎？

**A:** 不能。一旦放棄，該操作永久生效，無法撤銷。

#### Q: 為什麼要放棄許可權？

**A:** 放棄許可權可以提升專案透明度，增強社群信任。

#### Q: 放棄哪些許可權最重要？

**A:** 通常是 Mint（增發）和 Freeze（凍結）許可權，用來確保代幣供應和持有者賬戶的安全。

#### Q: 放棄許可權會影響代幣交易嗎？

**A:** 不會，代幣的正常交易和轉賬不受影響。

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**

\</cursor\_untrusted\_data\_1337>
