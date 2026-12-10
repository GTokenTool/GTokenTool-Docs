---
description: 黑洞分紅代幣：交易稅部分銷燬、部分獎勵銷燬者，BSC 部署費 0.01 BNB
---

# 黑洞分紅代幣發幣教程

黑洞分紅代幣會從買賣交易中收取手續費，一部分轉入黑洞地址銷燬，一部分獎勵主動把代幣轉入黑洞地址的持幣者。分紅用什麼幣、稅率怎麼分，都在部署時選定；分紅幣部署後不能修改。

分紅依賴真實交易量和使用者主動銷燬，不會憑空產生。這類合約邏輯複雜，交易 Gas 偏高，不建議在 ETH 等 Gas 昂貴的鏈上使用。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## 準備事項

1. 一個 EVM 錢包：MetaMask 或任意支援目標網路的瀏覽器錢包。安裝步驟見 [小狐狸錢包安裝教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 費用：BSC 上黑洞分紅代幣的平臺部署費為 **0.01 BNB**；其他網路以建立頁顯示的為準。鏈上 Gas 另付。
3. 代幣資訊：名稱、符號、精度（預設 18）和發行總量。精度和總量上鍊後不能改。
4. 營銷錢包：接收營銷手續費的地址，可以點「使用當前錢包」快速填入。
5. 分紅設定：交易所/路由、底池幣和分紅幣。底池幣、分紅幣請使用標準無稅 ERC-20；分紅幣部署後不可改。

## 操作步驟

### 1. 選擇網路並連線錢包

打開發幣頁 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在頂部網路選單裡選擇網路，點右上角「連線錢包」，選 **Injected**（瀏覽器擴充套件錢包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在頂部網路選單裡選擇網路</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>連線錢包時選擇 Injected</p></figcaption></figure>

### 2. 選擇黑洞分紅並填寫基礎資訊

在「選擇代幣型別」裡點 **黑洞分紅**，然後填寫代幣名稱、符號、精度、發行總量和營銷錢包地址。

<figure><img src="../.gitbook/assets/blackhole-form1-2026-12.png" alt=""><figcaption><p>選擇黑洞分紅並填寫基礎資訊</p></figcaption></figure>

### 3. 填寫交易對與分紅

在「交易對與分紅」裡選擇交易所/路由、底池幣和分紅幣，例如 PancakeSwap V2 + BNB + BNB。

下面的「功能選項」按需開啟，每個開關展開後是它自己的詳細設定：

* **開盤設定**：立即開盤或預約時間；不開時發幣後交易保持關閉，可稍後在控制台開啟。
* **買賣手續費設定**：買入/賣出稅分別設定，按比例分到營銷錢包、黑洞、流動性池和分紅。
* **殺機器人**：開盤後指定秒數內交易的地址會被拉黑。
* **增加持幣地址**：每筆交易向若干隨機地址分發最小單位代幣。
* **開啟限購**：限制單筆買賣和單地址最大持倉。
* **轉賬手續費**：錢包之間轉賬也扣稅（預設只對 DEX 買賣扣稅）。
* **推薦返利**：使用者轉 1 枚本代幣繫結上級，按級返利。

<figure><img src="../.gitbook/assets/blackhole-form2-2026-12.png" alt=""><figcaption><p>選擇交易對與分紅幣，按需開啟功能選項</p></figcaption></figure>

### 4. 核對費用並部署

頁面往下到「部署」區域，確認平臺部署服務費為 **0.01 BNB**，錢包網路手續費另計。點「建立代幣」，在錢包裡核對網路、平臺費和 Gas，確認交易後等待上鍊。

<figure><img src="../.gitbook/assets/blackhole-fee-2026-12.png" alt=""><figcaption><p>核對平臺費後點「建立代幣」</p></figcaption></figure>

### 5. 部署完成後

頁面給出合約地址和「代幣管理」入口。代幣建立後只能轉賬，還不能交易，需要到建池工具新增流動性後才能買賣。

## 結果與注意事項

* 分紅幣在部署時固定，之後不能修改。
* 黑洞地址沒有私鑰（`0x000000000000000000000000000000000000dEaD`），銷燬不可逆。
* 預設只對 DEX 買賣扣稅；開啟轉賬手續費後，錢包互轉也會扣。
* 分紅依賴真實交易量和銷燬行為，交易量低時分紅很少。
* 邏輯複雜，交易 Gas 比標準代幣高；不建議在 Gas 昂貴的鏈上使用。

## 常見問題

### Q: 分紅怎麼計算？

**A:** 按使用者銷燬數量佔全網銷燬量的比例加權分配，銷燬越多份額越高；分紅幣和分配比例在部署時設定。

### Q: 分紅幣可以換嗎？

**A:** 不能。分紅幣在部署時寫入合約，部署後不可修改。

### Q: 轉賬會扣稅嗎？

**A:** 預設只在 DEX 買賣時扣稅，錢包之間轉賬不扣；如果在「轉賬手續費」裡開啟，轉賬也會扣。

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
