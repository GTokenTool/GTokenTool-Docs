---
description: 使用代幣的凍結許可權，凍結或解凍單個或批次持幣賬戶。
icon: lock
---

# Solana 凍結帳戶教學

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana 凍結帳戶教學" — id: XrVueJz4BVL6Qrb7mTJk, path: /solana/chuang-jian-dai-bi/solana-block-wallet-address

***

### description: 使用代幣的凍結許可權，凍結或解凍單個或批次持幣賬戶。

## Solana 凍結帳戶教學

凍結賬戶工具讓持有凍結許可權（Freeze Authority）的專案方，鎖定指定使用者的代幣賬戶。賬戶被凍結後無法轉入該代幣，也無法轉出，相當於鏈上“拉黑”。之後也可以隨時解凍。支援 SPL 與 Token-2022 代幣。

常見用途：發生駭客攻擊或盜幣時凍結被盜資產，防止繼續轉移；限制惡意使用者、機器人對專案代幣的操作。工具支援單個地址操作，也可以先篩選持幣賬戶再批次執行。

### 準備事項

1. 建立代幣時保留了凍結許可權，並且當前連線的錢包就是凍結許可權地址。如果凍結許可權已放棄，則無法使用此功能。
2. 要凍結（或解凍）的目標地址：可以是持幣錢包地址，也可以是代幣賬戶地址。
3. 錢包內準備足夠的 SOL 支付費用和鏈上網路費。頁面右側“操作摘要”會顯示本次費用（截圖中單個凍結為 0.05 SOL，批次凍結為 0.0001 SOL / 地址，以頁面實際顯示為準）。

### 操作步驟

#### 1. 進入“凍結賬戶”頁面並連線錢包

開啟凍結賬戶頁面：[https://sol.gtokentool.com/zh-TW/Token/management/actions/freeze](https://sol.gtokentool.com/zh-TW/Token/management/actions/freeze)

連線錢包，並在網路節點中選擇 **Main**（主網）。

<figure><img src="../../.gitbook/assets/tw-20ipbQz1IYOochBznIhR-image.png" alt=""><figcaption><p>連線錢包並選擇網路</p></figcaption></figure>

#### 2. 選擇操作方式：單個凍結 / 解凍

頁面上方有兩種方式：“凍結 / 解凍”用於處理單個地址；“批次凍結 / 解凍”用於篩選持幣地址後批次處理（見第 4 步）。

單個操作時，點選“凍結 / 解凍”。它用於凍結或解凍一個持幣錢包或代幣賬戶。被凍結的賬戶無法轉入該代幣，也無法轉出。

<figure><img src="../../.gitbook/assets/zh-TW-freeze-02-form.png" alt=""><figcaption><p>單個凍結</p></figcaption></figure>

#### 3. 填寫地址，執行“凍結”或“解凍”

先在“代幣地址”中輸入代幣地址。載入後，右側“操作摘要”會顯示凍結許可權地址，以及當前錢包是否擁有許可權（顯示“當前錢包擁有許可權”時才能繼續）。

<figure><img src="../../.gitbook/assets/tw-QFrgSjWDuzIxyDSaAG89-image.png" alt=""><figcaption><p>輸入代幣地址</p></figcaption></figure>

然後在“操作地址”中依次完成：

1. **地址型別**：選擇“持幣錢包地址”或“代幣賬戶地址”。
2. **地址**：輸入要操作的地址。
3. **執行動作**：選擇“凍結”或“解凍”。

填好後，右側操作摘要會顯示代幣簡稱、目標地址持幣量和凍結狀態。核對無誤後點選右側按鈕，並在錢包中確認交易。

<figure><img src="../../.gitbook/assets/tw-ecrv6e7CJCmd9py0O7CE-image.png" alt=""><figcaption><p>選擇地址型別、輸入地址並選擇執行動作</p></figcaption></figure>

#### 4. 批次凍結 / 解凍

需要一次處理多個地址時，點選“批次凍結 / 解凍”。它會先篩選持幣地址，再統一對選中的賬戶執行凍結或解凍。

<figure><img src="../../.gitbook/assets/tw-EcZnL4kHUvZwTxJBZRdA-image.png" alt=""><figcaption><p>批次凍結</p></figcaption></figure>

**① 輸入代幣地址**：與單個操作相同，先填入代幣地址。

<figure><img src="../../.gitbook/assets/tw-eD7NTHFZlBhnT6iaLr63-image.png" alt=""><figcaption><p>輸入代幣地址</p></figcaption></figure>

**② 選擇地址型別和執行動作**：地址型別可選“持幣錢包地址”或“持幣賬戶地址”；執行動作選擇“凍結”或“解凍”。

<figure><img src="../../.gitbook/assets/tw-XgExOExIQpXPk8adjdbg-image.png" alt=""><figcaption><p>選擇地址型別以及執行動作</p></figcaption></figure>

**③ 設定篩選條件（選填）**：可填寫“持倉價值”（≥ 多少 SOL）和“代幣餘額”（≥ 多少）。持倉價值會按當前價格折算成持幣數量；兩項都填時，滿足任一條件的地址都會保留。

<figure><img src="../../.gitbook/assets/tw-Rg8GKlznrQHO7J88Xwlv-image.png" alt=""><figcaption><p>持倉價值、代幣餘額選填</p></figcaption></figure>

**④ 填寫白名單（選填）**：每行一個錢包地址。白名單裡的地址不會被凍結。

<figure><img src="../../.gitbook/assets/tw-fQJXNVC9xcL02nMGXUWh-image.png" alt=""><figcaption><p>白名單（排除項）</p></figcaption></figure>

**⑤ 生成凍結清單**：點選“查詢持幣錢包地址”，符合條件的地址會列入“黑名單”，並顯示地址數量。請逐一核對清單，然後提交批次操作，並在錢包中確認交易。

<figure><img src="../../.gitbook/assets/tw-JRj91oIk85MFNPMKgUvq-image.png" alt=""><figcaption><p>查詢持幣錢包地址，生成凍結清單</p></figcaption></figure>

### 結果與注意事項

* 操作完成後，可以在單個操作中重新輸入該地址，檢視右側“凍結狀態”確認結果。
* 凍結隻影響被凍結的賬戶，不影響代幣整體流通。
* 批次凍結前請仔細核對黑名單和白名單，避免誤凍結正常使用者。誤凍結的賬戶可以用“解凍”恢復。

### 常見問題

#### Q: 什麼是拉黑（凍結）功能？

**A:** 凍結賬戶是指暫時限制某個賬戶對該代幣的轉入和轉出。賬戶被凍結後無法轉入該代幣，也無法轉出或交易，直到被解凍。

#### Q: 誰有許可權凍結賬戶？

**A:** 只有持有該代幣 Freeze（凍結）許可權的錢包才能執行凍結操作。

#### Q: 被凍結的賬戶還能接收代幣嗎？

**A:** 不能。賬戶被凍結後無法轉入該代幣，也無法轉出。

#### Q: 凍結賬戶後如何解凍？

**A:** 持有 Freeze 許可權的錢包可以隨時在本功能頁面發起解凍：執行動作選擇“解凍”即可。

#### Q: 凍結賬戶會影響代幣的正常流通嗎？

**A:** 隻影響被凍結的賬戶，不影響代幣整體流通。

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
