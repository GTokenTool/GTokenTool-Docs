---
description: 建立質押挖礦礦池：設定每日獎勵、挖礦時長、鎖倉期與推薦返利，使用者質押代幣按秒挖獎勵。
---

# 建立質押挖礦

質押挖礦是把代幣放進礦池，按時間持續產出另一種代幣的玩法。使用者質押得越多、質押得越久，累計的獎勵越多；獎勵按秒累計，可以隨時領取，解押時拿回原來的代幣。

GTokenTool 的質押挖礦工具可以一鍵部署礦池：設定開始時間、挖礦時長、每日獎勵和鎖倉期即可。建立後用戶可以在礦池頁質押、解押和領取收益，專案方可以在管理頁補專案資料、調整鎖倉時長。



## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），錢包裡準備原生幣支付部署費與 Gas。
2. 確定兩個代幣：
   * **質押代幣**：使用者質押進來的代幣。
   * **獎勵代幣**：使用者挖到的獎勵，由建立者錢包發放。
3. 獎勵代幣要準備足額：**總獎勵 = 每日獎勵 × 挖礦天數**。部署時會先授權給即將建立的礦池，再由礦池從建立者錢包拉取。
4. 決定是否設定單地址最小/最大質押量、推薦返利和鎖倉期。

## 操作步驟

### 1. 連線錢包並選擇網路

開啟 [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56)，連線錢包並選擇網路。部署費按當前網路顯示。

<figure><img src="../.gitbook/assets/mx-mining-form.png" alt=""><figcaption><p>填寫挖礦引數</p></figcaption></figure>

### 2. 填寫挖礦引數

<figure><img src="../.gitbook/assets/mx-mining-form.png" alt=""><figcaption><p>填寫質押代幣、獎勵代幣與每日獎勵</p></figcaption></figure>

* **開始時間**：到點才開始計息，可以設為將來。
* **挖礦時長（天）**：礦池執行多少天。
* **質押代幣**：使用者質押進來的 ERC-20 代幣地址。
* **獎勵代幣**：使用者挖到的獎勵代幣地址。頁面會自動讀取名稱與精度。
* **所有者地址**：礦池管理員，可以修改專案資料與鎖倉時長。預設是當前錢包。
* **每日獎勵**：每天發放多少獎勵代幣，支援小數。

### 3. 可選限制

<figure><img src="../.gitbook/assets/mx2-mining-1.png" alt=""><figcaption><p>設定鎖倉期與單地址上限等可選限制</p></figcaption></figure>

* **最大質押**：限制每個地址最多質押多少。
* **最小質押**：限制每個地址至少質押多少。
* **推薦返利（%）**：邀請人可以從下級的挖礦收益裡分成。
* **鎖倉期（天）**：使用者質押後要等這麼多天才能解押；填 0 表示不鎖倉。

頁面會即時計算「總獎勵數量」，提交前核對它和錢包裡的獎勵代幣餘額是否匹配。

### 4. 核對費用並建立

頁面底部會顯示部署服務費。確認引數後點 `確認建立質押挖礦`，在錢包裡完成獎勵代幣授權並支付部署費和 Gas。授權額度足夠時會跳過授權，直接部署。

<figure><img src="../.gitbook/assets/mx2-mining-submit.png" alt=""><figcaption><p>核對部署費後建立礦池</p></figcaption></figure>

## 結果與注意事項

* 礦池會出現在 [質押挖礦列表](https://www.gtokentool.com/miningList)，使用者可以按質押代幣地址搜尋並進入質押頁。
* 礦池頁會展示參與人數、總質押量、起止時間、總髮放量、鎖倉時長和質押/獎勵代幣。使用者在這裡質押、解押和領取收益。

<figure><img src="../.gitbook/assets/mx-mining-pool.png" alt=""><figcaption><p>礦池頁展示的鏈上資料</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-mining-stake.png" alt=""><figcaption><p>使用者質押與領取收益</p></figcaption></figure>

* 所有者在 [礦池管理](https://www.gtokentool.com/mining/info?chainId=56) 裡可以：
  * 修改專案名稱、簡介、官網、Telegram、Twitter、YouTube，質押頁會展示這些資訊；
  * 修改鎖倉時長，修改後從使用者最後一次質押開始計算；
  * 檢視質押量、獎勵餘額等鏈上資訊。
* 除專案資料和鎖倉時長外，獎勵、時長、額度等引數在建立後不可修改。

<figure><img src="../.gitbook/assets/mx-mining-manage.png" alt=""><figcaption><p>礦池管理頁</p></figcaption></figure>

## 常見問題

### Q: 獎勵是怎麼計算的？

**A:** 按秒累計。礦池的每日獎勵固定，使用者按自己的質押量佔全網質押量的比例瓜分；頁面顯示的待領取收益是鏈上即時快照，可以隨時領取。

### Q: 使用者質押的代幣會被拿走嗎？

**A:** 不會。質押期間代幣由礦池合約保管，解押後返回給使用者。建立者需要準備的是獎勵代幣，不是使用者的質押代幣。

### Q: 鎖倉期內能解押嗎？

**A:** 不能。鎖倉期從使用者最後一次質押開始計算，到期後才能解押。鎖倉期內仍可領取已產出的獎勵。

### Q: 建立後還能改每日獎勵或挖礦時長嗎？

**A:** 不能。這兩個引數寫在合約裡。所有者可以修改專案資料與鎖倉時長，其他引數需要重新建立礦池。

### Q: 獎勵池發完了會怎樣？

**A:** 礦池仍可質押，但不再產生新的獎勵，需要專案方補充獎勵代幣後才會繼續發放。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
