---
description: 從當前錢包銷燬指定數量的代幣，減少代幣總供應量。燃燒不可撤銷。
icon: circle-minus
---

# Solana 代幣燃燒教學

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana 代幣燃燒教學" — id: CCin0ak7yZx0eEAnjDqa, path: /solana/chuang-jian-dai-bi/burn-token

***

### description: 從當前錢包銷燬指定數量的代幣，減少代幣總供應量。燃燒不可撤銷。

## Solana 代幣燃燒教學

GTokenTool 的代幣燃燒工具用於銷燬你錢包中的代幣：燃燒後，這部分代幣從當前錢包永久移除，代幣總供應量隨之減少。不需要編寫合約，選好代幣、填好數量並在錢包中確認即可。

專案方常用它執行通縮計劃或銷燬活動，向社群表明長期承諾。需要注意，燃燒本身不保證價格上漲。

### 準備事項

1. Solana 錢包，如 Phantom（[幻影錢包Phantom安裝教程](https://docs.gtokentool.com/auxiliary-tutorial/phantom-wallet-installation)）。
2. 錢包內準備足夠的 SOL。燃燒費用為 0.01 SOL；鏈上網路費由當前連線的錢包另行支付。
3. 要燃燒的代幣合約地址，以及計劃燃燒的數量。代幣需要在當前連線的錢包中。

### 操作步驟

#### 1. 連線錢包

開啟 [GTokenTool](https://www.gtokentool.com) 代幣燃燒頁面：[https://sol.gtokentool.com/zh-TW/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-TW/Token/management/actions/burn-token)

點選右上角連線錢包，選擇 Phantom 錢包，並在網路節點中選擇 **Main**（主網）。下圖使用測試網演示，實際操作請選擇 Main。

<figure><img src="../../.gitbook/assets/tw-zkewZOAnFIcllKx4elyw-image.png" alt=""><figcaption><p>連線錢包並選擇網路</p></figcaption></figure>

#### 2. 輸入要燃燒的代幣

在代幣地址輸入框中填入要燃燒的代幣地址。載入完成後，頁面會顯示該代幣的相關資訊，請確認是你要操作的代幣。

<figure><img src="../../.gitbook/assets/zh-TW-burn-token-02-form.png" alt=""><figcaption><p>輸入代幣並載入資訊</p></figcaption></figure>

#### 3. 設定燃燒數量

在“燃燒數量”中直接輸入數量，或點選 25%、50%、75%、全部，按比例自動填入。輸入框下方會顯示當前錢包的可燃燒餘額，可據此核對。

{% hint style="warning" %}
燃燒操作不可撤銷，銷燬的代幣將永久退出流通，無法恢復。
{% endhint %}

<figure><img src="../../.gitbook/assets/tw-WRz4R6Lb8MU8SOtRSxrd-image.png" alt=""><figcaption><p>輸入或選擇燃燒數量</p></figcaption></figure>

#### 4. 提交燃燒

再次核對數量後，點選“`確認燃燒`”，並在彈出的錢包視窗中確認交易。交易完成後，頁面會提示燃燒成功。

<figure><img src="../../.gitbook/assets/tw-y04QW0qZVWiYjpkGTal0-image.png" alt=""><figcaption><p>錢包確認</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/tw-7klid6eQ8f3ditGsaRXr-image.png" alt=""><figcaption><p>燃燒成功提示</p></figcaption></figure>

### 結果與注意事項

* 頁面提示燃燒成功後，錢包中的代幣餘額和代幣總供應量都會相應減少。
* 燃燒前請確認你完全理解燃燒的目的，以及它對專案經濟模型的影響。
* 燃燒不可逆，一旦執行，被燃燒的代幣將永久從流通中移除。提交前務必仔細檢查數量，數量填錯可能造成意外的經濟損失。

### 常見問題

#### Q: 關閉賬戶是什麼意思？

**A:** 你每收到一種新代幣，Solana 都會自動在你的地址下開設一個對應的代幣儲存賬戶。“關閉賬戶”就是把這個賬戶裡的代幣全部銷燬，並把賬戶關掉。關閉賬戶不影響你的錢包本身，不用擔心。

#### Q: NFT 可以銷燬嗎？

**A:** 這裡指加池子獲得的 LP 憑證。在 Orca 加池子獲得的是 NFT，暫不支援銷燬（燒池）；目前可以銷燬的是 Raydium 和 Meteora 的 LP。

#### Q: 燒池後還能撤回流動性嗎？

**A:** 不能。燒池後將永久無法撤出流動性。

#### Q: 燃燒操作可以撤銷嗎？

**A:** 不可以。燃燒後代幣被永久移除，無法恢復。

#### Q: 燃燒會直接拉昇價格嗎？

**A:** 燃燒本身不保證價格上漲，但減少供應可能產生稀缺效應。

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
