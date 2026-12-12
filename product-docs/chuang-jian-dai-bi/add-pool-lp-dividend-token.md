---
description: 加池（LP 分紅）代幣：交易稅按 LP 權重分給流動性提供者，BSC 部署費 0.05 BNB
---

# 加池（LP 分紅代幣）

加池（LP 分紅）代幣會把一部分買賣手續費按 LP 權重分給真實的流動性提供者：往池子里加過流動性、持有 LP 的地址按份額得分紅。想加深池子、降低滑點、鼓勵長期做市的專案適合這個型別。

## 影片教學

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

分紅只發給 LP，所以要先有流動性；頁面裡的「最低加池金額」用來擋住低於門檻的加池交易。

## 準備事項

1. 一個 EVM 錢包：MetaMask 或任意支援目標網路的瀏覽器錢包。安裝步驟見 [小狐狸錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 費用：BSC 上加池（LP 分紅）代幣的平臺部署費為 **0.05 BNB**；其他網路以建立頁顯示的為準。鏈上 Gas 另付。
3. 代幣資訊：名稱、符號、精度（預設 18）和發行總量。精度和總量上鍊後不能改。
4. 營銷錢包：接收營銷手續費的地址，可以點「使用當前錢包」快速填入。
5. 分紅設定：最低加池金額、交易所/路由、底池幣和分紅幣。

## 操作步驟

### 1. 選擇網路並連線錢包

打開發幣頁 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在頂部網路選單裡選擇網路，點右上角「連線錢包」，選 **Injected**（瀏覽器擴充套件錢包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在頂部網路選單裡選擇網路</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>連線錢包時選擇 Injected</p></figcaption></figure>

### 2. 選擇加池（LP 分紅）並填寫基礎資訊

在「選擇代幣型別」裡點 **加池（LP 分紅代幣）**，填寫代幣名稱、符號、精度、發行總量和營銷錢包地址。

<figure><img src="../.gitbook/assets/lp-form1-2026-12.png" alt=""><figcaption><p>選擇加池（LP 分紅）並填寫基礎資訊</p></figcaption></figure>

### 3. 填寫交易對與分紅設定

「最低加池金額」按交易對幣實際轉入 Pair 的數量填寫，例如 USDT 填 5、BNB 填等值數量；低於這個金額的加池交易會直接回滾。

接著選擇交易所/路由、底池幣和分紅幣。開啟「買賣手續費設定」後設置買入/賣出稅及 LP 分紅比例。

<figure><img src="../.gitbook/assets/lp-form2-2026-12.png" alt=""><figcaption><p>填寫最低加池金額並選擇交易對</p></figcaption></figure>

### 4. 核對費用並部署

確認「本次平臺部署服務費」為 **0.05 BNB**，錢包網路手續費另計。點「建立代幣」，在錢包裡核對網路、平臺費和 Gas，確認交易後等待上鍊。

<figure><img src="../.gitbook/assets/lp-fee-2026-12.png" alt=""><figcaption><p>核對平臺費後點「建立代幣」</p></figcaption></figure>

### 5. 部署完成後

頁面給出合約地址和「代幣管理」入口。代幣要能買賣，還需要自己建池新增流動性；有 LP 和交易量後才會產生分紅。

## 結果與注意事項

* 分紅只發給 LP 持有者，沒加池的地址沒有 LP 分紅。
* 低於最低加池金額的加池交易會回滾，填之前按交易對幣的實際數量確認。
* 分紅來自買賣手續費，交易量低時分紅很少。
* 預設只對 DEX 買賣扣稅；開啟轉賬手續費後，錢包互轉也會扣。

## 常見問題

### Q: 最低加池金額是什麼意思？

**A:** 按交易對幣實際轉入 Pair 的數量計算，低於這個數量的加池交易會直接失敗回滾。

### Q: 誰可以拿到 LP 分紅？

**A:** 在對應池子裡新增過流動性、持有 LP 的地址，按 LP 份額分配。

### Q: 沒加池會有分紅嗎？

**A:** 不會有。LP 分紅只發給流動性提供者。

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

