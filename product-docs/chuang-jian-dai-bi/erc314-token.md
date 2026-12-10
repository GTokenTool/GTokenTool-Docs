---
description: 席捲全球創新玩法、無需swap即可兌換、交易冷卻防夾子
---

# ERC314代幣

## 影片教程

{% embed url="https://youtu.be/EJruZv9vP_w" %}

## 1、介紹

314協議是一種新的實驗性代幣標準，該協議旨在降低使用者交易時高昂的交易費用與繁瑣的授權流程。和傳統的Swap不同，314協議實現了“轉賬即交易”的新型功效。

* 買幣：使用者將BNB轉入合約地址，即可獲得代幣
* 賣幣：使用者將代幣轉入合約地址，即可獲得BNB
* 交易冷卻：使用者在30S內只能交易一筆
* 鎖池：在設定的區塊範圍內，專案方無法撤池子

## 2、操作步驟

提示：請先安裝小狐狸錢包外掛，教程：[https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)

### (1) 連線錢包

進入建立頁面：[https://token.gtokentool.com/#/](https://token.gtokentool.com/#/)，點選右上角，連線小狐狸錢包，並切換到主網（這裡以BSC測試網為例)。

注：公鏈預設為錢包所在的公鏈。

完成後，會看到您的 “錢包地址” ，如下圖：

<figure><img src="https://lh7-us.googleusercontent.com/2gNL5Tmk66SC-5n-yP0q19PqA9mMByVVBFVPL06RtlpuPGp4dEzc1c7pNFsAV9SFE-9jfi-XGST3CXL4XZ524Jd2rHHPLsjaObZ-2doNmmVO4DZvMmjZDrlrcwKdYdLDnH4a9hUHSpjFIUreeHG3dF4" alt=""><figcaption><p>連線錢包</p></figcaption></figure>

### (2) 選擇代幣模式

點選下拉框，選擇“ERC314”。

<figure><img src="https://lh7-us.googleusercontent.com/qvc8KnVqywG9WzZDdcABeWpjHI5qO6CEHBQbDGj4r3lxOMc7HRcIUpQeqBqp-OecfoB6W6m2fbnxEX1OuJfHmIPE1PKqx_9oI9DZGUrUTJfRWHC-2dmQi6oOytQRWcorwnctEYmX3mEAlXYV5Pd4PlI" alt=""><figcaption><p>選擇ERC314</p></figcaption></figure>

### (3) 填寫您的代幣資訊

依次填寫代幣資訊，假設我們建立一個代幣叫——“G TOKEN”，填寫如下：

* **代幣全稱：**&#x47; TOKEN
* **代幣簡稱：**&#x47; T
* **代幣精度：**&#x31;8（小數點後的位數）
* **供應總量：**&#x31;0000（代幣數量）
* **營銷手續費（%）：**&#x32;（需為整數）
* **燃燒手續費（%）：**&#x32;（需為整數）
* **營銷錢包地址：**&#x30;x89ed16F6BCb78d05d38E4765C10CF89e2a782D77
* **請輸入流動性代幣餘額：**&#x32;000（池子需要新增多少代幣，不要超過代幣總量）
* **鎖N個小時：**&#x33;7025
* **持幣分紅手續費(%)：**&#x33;（需為整數）
* **最小持幣分紅數量：**&#x31;000
* **每小時燃燒底池（‰）：**&#x35;

<figure><img src="https://lh7-us.googleusercontent.com/8b8YwuccKdRGR7aP1j0k-ae-xjdyBDw7Ylspd1UZQxkG86WRUVu49i5MNrK_ELZVMN3nT9rgsuXcSGAar794UxHt2rLLULRwZ9ovb1BLUmQFREvBTo2qtaAOWrej4rQOCxFalzf9LgOJfAACh_KEaHk" alt="" width="563"><figcaption><p>填寫代幣資訊</p></figcaption></figure>

輸入完成後，點選“`建立代幣`”並支付gas費，就完成了。

## 常見問題 FAQ

### Q: 為什麼能轉賬不能交易？

**A:** 代幣建立完成之後，只能轉賬，還不能交易。要想使代幣可以交易，需要前往PancakeSwap建立一個流動性資金池才可以。教程：[https://docs.gtokentool.com/tw/qu-zhong-xin-hua-jiao-yi/create-liquidity](https://docs.gtokentool.com/tw/qu-zhong-xin-hua-jiao-yi/create-liquidity)

### Q: 營銷錢包分紅什麼幣？

**A:** 營銷錢包，持幣分紅，分該鏈的 Gas 幣（幣安鏈則分BNB）。

### Q: 許可權丟棄後，營銷錢包功能還在嗎？

**A:** 假設營銷錢包和許可權錢包是同一個，在你丟棄了許可權之後，並不影響營銷錢包功能的使用，同樣可以加池子、撤池子、控制流動性。

### Q: 怎麼計算初始代幣價格？

**A:** 初始價格 = “流動性代幣餘額”：“首次打 BNB 的數量”

### Q: 314協議可以用 USDT 或者 WBNB 交易或配對嗎？

**A:** 不支援，314協議交易只能通過 BNB 進行。

### Q: 為什麼Ave不顯示K線？

**A:** 由於ave有延遲，加池子之後，需要交易數筆，才能顯示K線。

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
