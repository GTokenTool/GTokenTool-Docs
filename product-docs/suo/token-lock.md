---
description: 把 ERC-20 代幣鎖定到指定時間，到期解鎖取回；支援延期與追加鎖定量。
---

# 建立代幣鎖

代幣鎖是把指定數量的代幣放進鎖倉合約，在解鎖時間之前任何人都不能提前取出。常用於團隊份額、社群金庫、投資者額度等需要公開承諾的場景。

鎖定記錄會寫在鏈上，社群可以在區塊瀏覽器上核對。到期後回到 [我的鎖定記錄](https://www.gtokentool.com/lockrecords?chainId=56) 解鎖即可取回。



## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），錢包裡準備原生幣支付 Gas。
2. 要鎖定的 ERC-20 代幣，以及足夠支付鎖定量的餘額。
3. 一個將來的解鎖時間。

{% hint style="warning" %}
如果代幣帶有轉賬稅、分紅（包括 LP 分紅）或單地址最大持幣限制，請先把當前網路的鎖倉合約地址加入白名單或排除名單。否則鎖倉轉賬可能被扣稅、分紅可能異常，或者因為超過單地址持倉上限導致鎖倉失敗。
{% endhint %}

頁面會顯示當前網路的鎖倉合約地址，不同網路地址不同。

## 操作步驟

### 1. 連線錢包並選擇網路

開啟 [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56)，連線錢包並選擇網路。

<figure><img src="../.gitbook/assets/lock2-connect-2026-12.png" alt=""><figcaption><p>連線錢包時選擇 Injected</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-tokenlock-form.png" alt=""><figcaption><p>填寫代幣鎖引數</p></figcaption></figure>

### 2. 填寫鎖定資訊

* **代幣地址**：要鎖定的 ERC-20 代幣合約地址。填入後會讀取代幣名稱、簡稱、精度和錢包餘額。
* **鎖定量**：要鎖定的代幣數量，不能超過錢包餘額。旁邊的 `最大` 可以一鍵填入全部餘額。
* **解鎖時間**：必須是將來的時間，到期後才能解鎖。
* **鎖名稱**：會寫進合約，可留空，例如「團隊鎖倉」，最多 200 字。

<figure><img src="../.gitbook/assets/lock2-token-form-2026-12.png" alt=""><figcaption><p>填寫代幣地址、鎖定量、解鎖時間和鎖名稱</p></figcaption></figure>

### 3. 提交

首次鎖定需要先授權代幣給鎖倉合約；授權額度足夠時會跳過授權，直接鎖定。

<figure><img src="../.gitbook/assets/lock2-token-submit-2026-12.png" alt=""><figcaption><p>點「確認鎖定」，在錢包裡完成授權和鎖定</p></figcaption></figure>

點 `確認鎖定`，在錢包裡完成授權和鎖定交易。成功後可以在 [我的鎖定記錄](https://www.gtokentool.com/lockrecords?chainId=56) 看到這條鎖。

## 結果與注意事項

* 在 [我的鎖定記錄](https://www.gtokentool.com/lockrecords?chainId=56) 裡可以檢視鎖定中、可解鎖、已解鎖的數量和解鎖時間。
* 到期後點 `解鎖` 取回代幣。
* 未到期時還能：
  * `增加鎖的時長`：把解鎖時間改到更晚；
  * `加鎖量`：追加代幣。合約只支援增加鎖定量，不支援減少。

更完整的操作說明見 [我的鎖定記錄：解鎖、延期與加鎖](lock-records.md)。

<figure><img src="../.gitbook/assets/lock2-records-2026-12.png" alt=""><figcaption><p>建立後可在「我的鎖定記錄」檢視</p></figcaption></figure>

## 常見問題

### Q: 鎖倉後能提前解鎖嗎？

**A:** 不能。解鎖時間寫在鎖倉合約裡，到期前任何人都無法提前取出——這正是鎖倉對社群有說服力的原因。

### Q: 鎖倉時間能改嗎？

**A:** 可以延長，不能提前。在「我的鎖定記錄」裡點「增加鎖的時長」，選一個更晚的時間即可。

### Q: 可以分多次鎖嗎？

**A:** 可以。每次鎖定會生成一條獨立記錄；也可以在已有記錄上點「加鎖量」追加數量。

### Q: 鎖倉資料公開嗎？

**A:** 公開。鎖倉合約地址、解鎖時間和數量都寫在鏈上，社群可以在區塊瀏覽器上核對。

### Q: 為什麼提示代幣帶稅或分紅要先加白名單？

**A:** 因為鎖倉合約會被當作一個普通地址接收代幣。如果代幣在轉賬時扣稅、分紅或限制單地址持倉，鎖倉可能被扣稅、分紅異常或直接失敗。把鎖倉合約加入白名單或排除名單後再鎖。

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
