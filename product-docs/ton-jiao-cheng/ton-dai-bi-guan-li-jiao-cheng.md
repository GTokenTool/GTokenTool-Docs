---
description: 檢視代幣資訊、轉賬，以及增發、銷燬、更新後設資料和放棄所有權。
---

# TON代幣管理教程（檢視、轉賬、增發、銷燬、放棄所有權）

管理代幣頁面會列出錢包持有或管理的 Jetton，點進代幣詳情可以看餘額、總供應量、管理員和後設資料。代幣詳情頁還提供轉賬、增發、銷燬、更新後設資料和放棄所有權等操作；增發和放棄所有權各收 2 TON 平臺服務費，Gas 另付。

## 準備事項

1. Tonkeeper 錢包（[Tonkeeper錢包安裝教程](https://docs.gtokentool.com/tw/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）。
2. 持有或管理目標代幣的錢包；只查看代幣資訊時可以不連線錢包。
3. 目標代幣的名稱、簡稱或 Jetton 主合約地址。
4. 增發和放棄所有權各收 2 TON 服務費；轉賬、銷燬、更新後設資料只需鏈上 Gas，具體以錢包確認頁為準。

## 操作步驟

### 1. 開啟管理代幣並連線錢包

開啟頁面：[https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

點選右上角「連線錢包」，選擇 Tonkeeper 並確認。連線後，頁面會列出錢包持有或管理的 Jetton。

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="管理代幣列表"><figcaption><p>管理代幣：列表、搜尋和開啟代幣</p></figcaption></figure>

### 2. 找到代幣

* **從列表進入：** 連線錢包後，在「代幣列表」裡按名稱、簡稱或餘額找到代幣，點選進入詳情。
* **按地址開啟：** 在搜尋框貼上 Jetton 主合約地址，點「開啟」，不連線錢包也可以檢視代幣資訊。

### 3. 檢視代幣資訊

代幣詳情頁會顯示代幣名稱、簡稱、總供應量、持幣地址數、精度、管理員地址和後設資料狀態。管理員還會看到「增發」「編輯代幣」「放棄所有權」等入口；右側「我的錢包」可以直接轉賬。

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="代幣詳情頁"><figcaption><p>紅框：增發、編輯代幣、放棄所有權</p></figcaption></figure>

### 4. 轉賬

在右側「我的錢包」卡片填寫：

* **收款人錢包地址**：TON 地址有多個版本，務必核對完整地址；
* **轉賬金額**：按代幣精度填寫，頁面會顯示可用餘額。

點選「轉賬」，在 Tonkeeper 中確認交易。轉賬只收鏈上 Gas，平臺不額外收費。

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="代幣轉賬"><figcaption><p>紅框：收款地址和轉賬金額，確認後點「轉賬」</p></figcaption></figure>

### 5. 管理員操作

代幣詳情頁會根據當前錢包許可權顯示操作入口。不是管理員時，增發、編輯代幣和放棄所有權不會出現。

#### 增發

點選頂部「增發」，輸入要增加的數量，頁面會提示平臺服務費 2 TON，Gas 另付。點「提交」並在錢包確認後，總供應量增加。

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="增發代幣"><figcaption><p>增發：輸入數量，平臺服務費 2 TON</p></figcaption></figure>

#### 更新後設資料

點選「編輯代幣」，可以替換 Logo、修改代幣全稱、簡稱和簡介。確認無誤後點「儲存」，在錢包裡確認交易。

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="編輯代幣"><figcaption><p>編輯代幣：替換 Logo、修改名稱/簡稱/簡介</p></figcaption></figure>

#### 放棄所有權

點選管理員地址旁的「放棄所有權」，彈窗會列出放棄後不能做的操作：修改 Logo、繼續增發、修改名稱和簡介。確認後點「放棄」，平臺服務費 2 TON，Gas 另付，操作不可逆。

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="放棄所有權"><figcaption><p>放棄所有權：確認後不可撤銷</p></figcaption></figure>

#### 銷燬

銷燬會減少代幣供應量，只需要鏈上 Gas；確認數量和代幣合約後再簽名。

## 結果與注意事項

* 轉賬或操作成功後，代幣詳情頁的餘額、總供應量和管理員狀態會更新，也可以在 TON 區塊瀏覽器核對交易。
* 增發和放棄所有權各收 2 TON 平臺服務費；其他操作只收鏈上 Gas，具體以錢包確認頁為準。
* 放棄所有權後，管理員會顯示「所有權已放棄」，之後不能再增發、修改資訊或重新拿回許可權。
* 轉賬、銷燬和放棄所有權都不可撤銷，簽名前核對地址、數量和代幣合約。

## 常見問題

### Q: 管理頁看不到我建立的代幣？

**A:** 先確認連線的是建立或持有該代幣的錢包；也可以直接貼上 Jetton 主合約地址，點「開啟」進入詳情。

### Q: 增發和放棄所有權要多少錢？

**A:** 各收 2 TON 平臺服務費，鏈上 Gas 另付，以錢包確認頁顯示的金額為準。

### Q: 放棄所有權後還能改代幣資訊嗎？

**A:** 不能。放棄所有權不可逆，之後無法再增發或修改名稱、簡稱、簡介和 Logo。

### Q: 轉賬收平臺服務費嗎？

**A:** 不收，平臺只收鏈上 Gas。確認收款地址和數量後，在錢包裡確認即可。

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
