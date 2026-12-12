---
description: 營銷回流代幣：交易稅自動進入營銷錢包並回流流動性，BSC 部署費 0.05 BNB
---

# 營銷回流代幣

營銷回流代幣會從買賣交易中收取手續費，自動進入營銷錢包、迴流到流動性池，也可以選擇銷燬。營銷資金隨真實交易自動累積，不依賴每次手動收款，適合需要長期推廣預算的專案。

## 影片教學

{% embed url="https://youtu.be/St1s7sSG4ug" %}

買入和賣出稅率可以分別設定；迴流部分會繼續補充池子，讓流動性隨交易量變厚。

## 準備事項

1. 一個 EVM 錢包：MetaMask 或任意支援目標網路的瀏覽器錢包。安裝步驟見 [小狐狸錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 費用：BSC 上營銷回流代幣的平臺部署費為 **0.05 BNB**；其他網路以建立頁顯示的為準。鏈上 Gas 另付。
3. 代幣資訊：名稱、符號、精度（預設 18）和發行總量。精度和總量上鍊後不能改。
4. 營銷錢包：接收營銷手續費的地址，可以點「使用當前錢包」快速填入。
5. 交易對：交易所/路由和底池幣，建議使用標準無稅 ERC-20。

## 操作步驟

### 1. 選擇網路並連線錢包

打開發幣頁 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在頂部網路選單裡選擇網路，點右上角「連線錢包」，選 **Injected**（瀏覽器擴充套件錢包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在頂部網路選單裡選擇網路</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>連線錢包時選擇 Injected</p></figcaption></figure>

### 2. 選擇營銷回流代幣並填寫基礎資訊

在「選擇代幣型別」裡點 **營銷回流代幣**，填寫代幣名稱、符號、精度、發行總量和營銷錢包地址。

<figure><img src="../.gitbook/assets/marketing-form1-2026-12.png" alt=""><figcaption><p>選擇營銷回流代幣並填寫基礎資訊</p></figcaption></figure>

### 3. 填寫交易對與功能選項

在「交易對與分紅」裡選擇交易所/路由和底池幣，例如 PancakeSwap V2 + BNB。迴流手續費會自動加回這個池子。

「功能選項」按需開啟：開盤設定、買賣手續費設定（營銷/迴流/銷燬比例）、殺機器人、增加持幣地址、開啟限購、轉賬手續費、推薦返利。不開啟「買賣手續費設定」時不收買賣稅，前述限購等選項也不生效。

<figure><img src="../.gitbook/assets/marketing-form2-2026-12.png" alt=""><figcaption><p>選擇交易對，按需配置手續費與功能</p></figcaption></figure>

### 4. 核對費用並部署

確認「本次平臺部署服務費」為 **0.05 BNB**，錢包網路手續費另計。點「建立代幣」，在錢包裡核對網路、平臺費和 Gas，確認交易後等待上鍊。

<figure><img src="../.gitbook/assets/marketing-fee-2026-12.png" alt=""><figcaption><p>核對平臺費後點「建立代幣」</p></figcaption></figure>

### 5. 部署完成後

頁面給出合約地址和「代幣管理」入口。代幣要能買賣，還需要到建池工具新增流動性。

## 結果與注意事項

* 賣出手續費進入營銷錢包，迴流部分自動補充流動性，銷燬比例由你在手續費設定裡決定。
* 買入、賣出稅率可以不同；稅率比例在買賣手續費設定裡分別填寫。
* 預設只對 DEX 買賣扣稅；開啟轉賬手續費後，錢包互轉也會扣。
* 部署後能改哪些引數，以代幣控制台顯示的為準。

## 常見問題

### Q: 營銷手續費怎麼分配？

**A:** 在「買賣手續費設定」裡分別設定營銷、迴流和銷燬的比例；營銷部分進營銷錢包，迴流部分加回底池，銷燬部分打進黑洞地址。

### Q: 不開買賣手續費會怎樣？

**A:** 不收買入/賣出稅，也不會產生營銷回流；單筆限購等設定同樣不生效。

### Q: 轉賬會扣稅嗎？

**A:** 預設只在 DEX 買賣時扣稅；開啟「轉賬手續費」後，錢包之間轉賬也會扣。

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

