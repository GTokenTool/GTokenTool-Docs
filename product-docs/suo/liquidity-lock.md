---
description: 鎖定 DEX 流動性憑證（LP 代幣），公開流動性承諾，到期解鎖取回。
---

# 鎖定流動性（LP Lock）

鎖定流動性鎖的是 DEX 的 LP 代幣（流動性憑證）。LP 代幣被鎖住後，任何人都不能在解鎖前撤池，專案方可以藉此向社群公開流動性承諾。

鎖定的是 LP 代幣本身，不是池子裡的兩種資產；鎖倉期間使用者仍然可以正常買賣，只是流動性無法被撤走。



## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），錢包裡準備原生幣支付 Gas。
2. 已經建立好的流動性池，以及對應的 LP 代幣。
3. 一個將來的解鎖時間。

{% hint style="warning" %}
如果代幣帶有轉賬稅、分紅（包括 LP 分紅）或單地址最大持幣限制，請先把當前網路的鎖倉合約地址加入白名單或排除名單。否則鎖倉轉賬可能被扣稅、分紅可能異常，或者因為超過單地址持倉上限導致鎖倉失敗。
{% endhint %}

## 操作步驟

### 1. 連線錢包並選擇網路

開啟 [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56)，連線錢包並選擇網路。

如果你是從代幣控制台的流動性入口進來的，頁面會自動預填當前池子的 LP 代幣地址，可以直接跳到第 3 步。

<figure><img src="../.gitbook/assets/lock2-connect-2026-12.png" alt=""><figcaption><p>連線錢包時選擇 Injected</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-lplock-form.png" alt=""><figcaption><p>選擇交易對並解析 LP 代幣地址</p></figcaption></figure>

### 2. 解析 LP 代幣地址

* **DEX 路由**：選擇建立流動性時用的 DEX，例如 PancakeSwap V2。
* **代幣地址 / 交易對代幣地址**：填入交易對的兩個代幣。可以直接選常用底池幣，也可以貼上任意代幣地址。
* 點 `解析 LP 地址`，頁面會從所選 DEX 的 factory 推匯出 LP 代幣地址，並顯示名稱與精度。

也可以切到手動模式，直接填 LP 代幣合約地址。

### 3. 填寫鎖定引數

* **鎖定量（LP 代幣）**：要鎖定的 LP 代幣數量，不能超過錢包餘額。
* **解鎖時間**：必須是將來的時間。
* **鎖名稱**：會寫進合約，可留空，例如「流動性鎖定 2 年」。

<figure><img src="../.gitbook/assets/lock2-lp-form-2026-12.png" alt=""><figcaption><p>選擇交易對、解析 LP 地址並填寫鎖定引數</p></figcaption></figure>

### 4. 提交

首次鎖定需要先授權 LP 代幣給鎖倉合約；授權額度足夠時會跳過授權。

點 `確認鎖定流動性`，在錢包裡完成授權和鎖定交易。成功後可以在 [我的鎖定記錄](https://www.gtokentool.com/lockrecords?chainId=56) 看到這條 LP 鎖。

<figure><img src="../.gitbook/assets/lock2-lp-submit-2026-12.png" alt=""><figcaption><p>核對無誤後點「提交」，在錢包裡授權並鎖定</p></figcaption></figure>

## 結果與注意事項

* 在 [我的鎖定記錄](https://www.gtokentool.com/lockrecords?chainId=56) 裡，代幣鎖和 LP 鎖會一起列出，可以檢視鎖定量、已解鎖數量、解鎖時間和狀態。
* 到期後點 `解鎖` 取回 LP 代幣。
* 未到期時可以 `增加鎖的時長` 或 `加鎖量`；合約不支援減少鎖定量。
* 鎖倉不影響交易，使用者仍可正常買賣，只是池子的流動性在解鎖前無法被撤走。

<figure><img src="../.gitbook/assets/lock2-records-2026-12.png" alt=""><figcaption><p>建立後可在「我的鎖定記錄」檢視</p></figcaption></figure>

## 常見問題

### Q: 鎖的是代幣還是 BNB？

**A:** 鎖的是 LP 代幣。LP 代幣代表你在池子裡的份額，鎖住它就等於鎖住對應比例的流動性。

### Q: 鎖流動性會影響使用者交易嗎？

**A:** 不會。使用者仍然可以正常買賣，只是專案方在解鎖前無法撤走被鎖的那部分流動性。

### Q: 能提前解鎖嗎？

**A:** 不能。解鎖時間寫在合約裡，到期前無法提前取出。

### Q: 鎖倉時間能改嗎？

**A:** 可以延長，不能提前。在「我的鎖定記錄」裡點「增加鎖的時長」即可。

### Q: 為什麼解析不出 LP 地址？

**A:** 先確認 DEX 選對了，兩個代幣地址正確，並且這個交易對確實在該 DEX 上建立過流動性。解析失敗時也可以改為手動填寫 LP 代幣地址。

### Q: 忘記解鎖時間怎麼辦？

**A:** 連線當時鎖倉的錢包，開啟 [我的鎖定記錄](https://www.gtokentool.com/lockrecords?chainId=56)，每條記錄都會顯示解鎖時間和當前狀態。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
