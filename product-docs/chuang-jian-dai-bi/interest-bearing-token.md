---
description: 持幣生息（複利）代幣：持幣餘額按每日利率複利增長，BSC 部署費 0.05 BNB
---

# 持幣生息（複利）代幣

持幣生息（複利）代幣在設定的時間內，讓持幣餘額按每日利率持續複利增長：餘額隨時間自動變多，到期後停止增長並保持最終值，不會回落到本金。

## 影片教學

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

適合有明確長期持有激勵的專案。複利引數可以部署時就設，也可以先不開、之後在代幣控制台補設；開始複利之後引數鎖定。

## 準備事項

1. 一個 EVM 錢包：MetaMask 或任意支援目標網路的瀏覽器錢包。安裝步驟見 [小狐狸錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 費用：BSC 上持幣生息代幣的平臺部署費為 **0.05 BNB**；其他網路以建立頁顯示的為準。鏈上 Gas 另付。
3. 代幣資訊：名稱、符號、精度（預設 18）和發行總量。精度和總量上鍊後不能改。
4. 營銷錢包：接收營銷手續費的地址，可以點「使用當前錢包」快速填入。
5. 複利引數：每日利率、生效起始時間和有效天數；不開啟時部署後不產生利息。

## 操作步驟

### 1. 選擇網路並連線錢包

打開發幣頁 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在頂部網路選單裡選擇網路，點右上角「連線錢包」，選 **Injected**（瀏覽器擴充套件錢包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在頂部網路選單裡選擇網路</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>連線錢包時選擇 Injected</p></figcaption></figure>

### 2. 選擇持幣生息並填寫基礎資訊

在「選擇代幣型別」裡點 **持幣生息（複利）代幣**，填寫代幣名稱、符號、精度、發行總量和營銷錢包地址。

<figure><img src="../.gitbook/assets/interest-form1-2026-12.png" alt=""><figcaption><p>選擇持幣生息並填寫基礎資訊</p></figcaption></figure>

### 3. 設定複利與手續費

在「功能選項」裡開啟「複利設定」：填寫每日複利利率、生效起始時間和有效天數；到期後餘額停止增長並保持最終值。

再按需設定買入/賣出稅和營銷回流等引數。複利類代幣的交易邏輯更復雜，Gas 也會比標準代幣高。

<figure><img src="../.gitbook/assets/interest-form2-2026-12.png" alt=""><figcaption><p>設定複利引數和手續費</p></figcaption></figure>

### 4. 核對費用並部署

確認「本次平臺部署服務費」為 **0.05 BNB**，錢包網路手續費另計。點「建立代幣」，在錢包裡核對網路、平臺費和 Gas，確認交易後等待上鍊。

<figure><img src="../.gitbook/assets/interest-fee-2026-12.png" alt=""><figcaption><p>核對平臺費後點「建立代幣」</p></figcaption></figure>

### 5. 部署完成後

頁面給出合約地址和「代幣管理」入口。代幣要能買賣，還需要到建池工具新增流動性。

## 結果與注意事項

* 開始複利之前可以修改引數；一旦開始複利就鎖定，不能再改。
* 關閉複利只是停止產生利息，之後仍可重新開啟。
* 到期後餘額停止增長並保持最終值，不會回落到本金。
* 部署時不開復利，之後可以在代幣控制台補設。
* 複利類合約 Gas 偏高，不適合在 Gas 昂貴的鏈上頻繁交易。

## 常見問題

### Q: 複利開始後還能改利率嗎？

**A:** 不能。開始複利前可以改，開始後引數鎖定。

### Q: 關閉複利會怎樣？

**A:** 只是停止產生利息，餘額保持當前值，之後還能重新開啟。

### Q: 到期後會怎樣？

**A:** 到期後停止增長，餘額保持最終值，不會回落到本金。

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

