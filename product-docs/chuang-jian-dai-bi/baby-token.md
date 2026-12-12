---
description: 持幣分紅代幣：交易稅兌換成分紅幣按持倉發放，BSC 部署費 0.05 BNB
---

# 持幣分紅代幣

持幣分紅代幣會把一部分買賣手續費兌換成指定的分紅幣，按持幣權重發給達到最低持倉要求的持幣者。持幣越多、持有越久，分到的越多。

## 影片教學

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

分紅來自真實交易，交易量決定分紅多少；合約邏輯比標準代幣複雜，交易 Gas 偏高。

## 準備事項

1. 一個 EVM 錢包：MetaMask 或任意支援目標網路的瀏覽器錢包。安裝步驟見 [小狐狸錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 費用：BSC 上持幣分紅代幣的平臺部署費為 **0.05 BNB**；其他網路以建立頁顯示的為準。鏈上 Gas 另付。
3. 代幣資訊：名稱、符號、精度（預設 18）和發行總量。精度和總量上鍊後不能改。
4. 營銷錢包：接收營銷手續費的地址，可以點「使用當前錢包」快速填入。
5. 分紅設定：交易所/路由、底池幣和分紅幣。底池幣、分紅幣請使用標準無稅 ERC-20。

## 操作步驟

### 1. 選擇網路並連線錢包

打開發幣頁 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在頂部網路選單裡選擇網路，點右上角「連線錢包」，選 **Injected**（瀏覽器擴充套件錢包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在頂部網路選單裡選擇網路</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>連線錢包時選擇 Injected</p></figcaption></figure>

### 2. 選擇持幣分紅並填寫基礎資訊

在「選擇代幣型別」裡點 **持幣分紅**，填寫代幣名稱、符號、精度、發行總量和營銷錢包地址。

<figure><img src="../.gitbook/assets/holder-form1-2026-12.png" alt=""><figcaption><p>選擇持幣分紅並填寫基礎資訊</p></figcaption></figure>

### 3. 填寫交易對與分紅設定

在「交易對與分紅」裡選擇交易所/路由、底池幣和分紅幣。分紅幣就是要發給持幣者的代幣，例如 BNB 或穩定幣。

「功能選項」裡開啟「買賣手續費設定」，設定買入/賣出稅以及分紅比例；分紅門檻等細節在展開後的設定裡填寫。分紅類代幣開啟手續費後，買入和賣出分紅手續費不能同時為 0，否則不會產生分紅。

<figure><img src="../.gitbook/assets/holder-form2-2026-12.png" alt=""><figcaption><p>選擇分紅幣並設定手續費</p></figcaption></figure>

### 4. 核對費用並部署

確認「本次平臺部署服務費」為 **0.05 BNB**，錢包網路手續費另計。點「建立代幣」，在錢包裡核對網路、平臺費和 Gas，確認交易後等待上鍊。

<figure><img src="../.gitbook/assets/holder-fee-2026-12.png" alt=""><figcaption><p>核對平臺費後點「建立代幣」</p></figcaption></figure>

### 5. 部署完成後

頁面給出合約地址和「代幣管理」入口。代幣要能買賣，還需要到建池工具新增流動性；有交易量後才會產生分紅。

## 結果與注意事項

* 分紅按持幣權重分配，沒達到最低持倉要求的地址分不到。
* 分紅來自買賣手續費，交易量低時分紅很少。
* 未被分配或兌換失敗的手續費會回到營銷錢包。
* 預設只對 DEX 買賣扣稅；開啟轉賬手續費後，錢包互轉也會扣。
* 分紅類合約 Gas 偏高，不適合在 Gas 昂貴的鏈上頻繁交易。

## 常見問題

### Q: 怎麼才能分到分紅？

**A:** 持有代幣並達到頁面設定的最低持倉要求，交易產生手續費後按持倉權重自動分配。

### Q: 分紅幣可以換嗎？

**A:** 分紅幣在部署時選定，部署後以合約和控制台顯示的可改項為準。

### Q: 為什麼沒有分紅？

**A:** 先確認代幣有真實交易量、分紅手續費沒有設成 0，且持幣量達到門檻。

### Q: 發完就能交易嗎？

**A:** 不能。需要先到建池工具新增流動性，代幣才能買賣。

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

