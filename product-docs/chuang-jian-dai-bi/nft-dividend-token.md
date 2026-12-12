---
description: NFT 分紅 + LP 分紅代幣：交易稅同時分給 NFT 持有者和 LP，BSC 部署費 0.05 BNB
---

# NFT分紅+ LP分紅代幣

NFT 分紅 + LP 分紅代幣會把買賣手續費同時分給兩部分人：持有指定 NFT 集合的地址，和往池子里加過流動性的 LP。適合已經有 NFT 社群、想把 NFT 和代幣繫結的專案。

## 影片教學

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

NFT 合約只能是平臺發行、不可銷燬的集合；用其他 ERC-721 可能導致卡牌漏掃或分紅髮不出去。

## 準備事項

1. 一個 EVM 錢包：MetaMask 或任意支援目標網路的瀏覽器錢包。安裝步驟見 [小狐狸錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 費用：BSC 上 NFT 分紅 + LP 分紅代幣的平臺部署費為 **0.05 BNB**；其他網路以建立頁顯示的為準。鏈上 Gas 另付。
3. 代幣資訊：名稱、符號、精度（預設 18）和發行總量。精度和總量上鍊後不能改。
4. NFT 合約地址：只支援平臺發行的不可銷燬 NFT 集合。
5. 分紅設定：每張 NFT 每次分紅（按分紅幣計價，預設 0.005）、最低加池金額、交易所/路由、底池幣和分紅幣。

## 操作步驟

### 1. 選擇網路並連線錢包

打開發幣頁 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在頂部網路選單裡選擇網路，點右上角「連線錢包」，選 **Injected**（瀏覽器擴充套件錢包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在頂部網路選單裡選擇網路</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>連線錢包時選擇 Injected</p></figcaption></figure>

### 2. 選擇 NFT 分紅 + LP 分紅並填寫基礎資訊

在「選擇代幣型別」裡點 **NFT 分紅 + LP 分紅**，填寫代幣名稱、符號、精度、發行總量和營銷錢包地址。

<figure><img src="../.gitbook/assets/nft-form1-2026-12.png" alt=""><figcaption><p>選擇 NFT 分紅 + LP 分紅並填寫基礎資訊</p></figcaption></figure>

### 3. 填寫 NFT、交易對與分紅設定

依次填寫：

* **NFT 合約地址**：僅支援平臺發行、不可銷燬的 NFT 集合。
* **每張 NFT 每次分紅**：按分紅幣計價，預設 0.005；買賣或普通轉賬時檢查分紅路由余額並自動發放。
* **最低加池金額**：按交易對幣實際轉入 Pair 的數量填寫，低於該金額的加池交易會回滾。
* **交易所/路由、底池幣、分紅幣**。

<figure><img src="../.gitbook/assets/nft-form2-2026-12.png" alt=""><figcaption><p>填寫 NFT 合約、分紅金額與交易對</p></figcaption></figure>

### 4. 核對費用並部署

確認「本次平臺部署服務費」為 **0.05 BNB**，錢包網路手續費另計。點「建立代幣」，在錢包裡核對網路、平臺費和 Gas，確認交易後等待上鍊。

<figure><img src="../.gitbook/assets/nft-fee-2026-12.png" alt=""><figcaption><p>核對平臺費後點「建立代幣」</p></figcaption></figure>

### 5. 部署完成後

頁面給出合約地址和「代幣管理」入口。代幣要能買賣，還需要到建池工具新增流動性；有交易量後才會產生 NFT 和 LP 分紅。

## 結果與注意事項

* NFT 合約必須是平臺發行、不可銷燬的集合，否則可能漏掃或發不出分紅。
* NFT 分紅和 LP 分紅同時發放，兩部分比例在手續費設定裡配置。
* 分紅來自買賣手續費，交易量低時分紅很少。
* 預設只對 DEX 買賣扣稅；開啟轉賬手續費後，錢包互轉也會扣。

## 常見問題

### Q: 可以用自己的 NFT 合約嗎？

**A:** 不建議。只支援平臺發行、不可銷燬的 NFT 集合；使用其他 ERC-721 可能導致卡牌漏掃或分紅無法正常發放。

### Q: NFT 分紅怎麼發？

**A:** 買賣或普通轉賬時檢查分紅路由余額，按每張 NFT 的設定金額自動發放給 NFT 持有者。

### Q: NFT 和 LP 的分紅比例能調嗎？

**A:** 在「買賣手續費設定」裡分別配置 NFT 分紅和 LP 分紅的比例。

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

