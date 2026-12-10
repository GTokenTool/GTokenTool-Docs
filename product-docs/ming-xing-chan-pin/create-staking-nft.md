---
description: 建立 NFT 質押礦池：使用者質押指定 NFT 集合，按秒挖獎勵，支援鎖倉期與推薦返利。
---

# 建立質押 NFT 挖礦

質押 NFT 挖礦是把 NFT 放進礦池，按時間持續產出獎勵代幣。使用者一次可以質押多個 NFT，獎勵按秒累計、隨時領取，解押時拿回同一批 NFT。

建立流程和 [建立質押挖礦](create-mining.md) 基本一致，區別是質押物從 ERC-20 換成了 NFT 集合。



## 準備事項

1. 一個 EVM 錢包（[小狐狸 MetaMask 安裝教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)），錢包裡準備原生幣支付部署費與 Gas。
2. 要接受的 **NFT 合約地址**。礦池只接受這一個集合裡的 NFT，質押前使用者需要先授權 NFT。
3. **獎勵代幣**：使用者挖到的獎勵，由建立者錢包發放。按「每日獎勵 × 天數」準備足額獎勵代幣。
4. 決定是否設定鎖倉期與推薦返利。

## 操作步驟

### 1. 連線錢包並選擇網路

開啟 [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56)，連線錢包並選擇網路。

<figure><img src="../.gitbook/assets/mx-pledge-nft-form.png" alt=""><figcaption><p>填寫質押 NFT 挖礦引數</p></figcaption></figure>

### 2. 填寫挖礦引數

<figure><img src="../.gitbook/assets/mx-pledge-nft-form.png" alt=""><figcaption><p>填寫 NFT 合約、獎勵代幣與每日獎勵</p></figcaption></figure>

* **開始時間**：到點才開始計息。
* **挖礦時長（天）**：礦池執行多少天。
* **NFT 合約地址**：只接受這個集合裡的 NFT。
* **獎勵代幣**：使用者挖到的獎勵代幣地址。
* **所有者地址**：礦池管理員，可以修改專案資料與鎖倉時長，預設當前錢包。
* **每日獎勵**：每天發放多少獎勵代幣，支援小數。

### 3. 可選限制

<figure><img src="../.gitbook/assets/mx2-staking-1.png" alt=""><figcaption><p>設定鎖倉期與單地址上限等可選限制</p></figcaption></figure>

開啟對應的開關後可以設定：

* **最大質押 / 最小質押**：限制每個地址的質押數量。
* **推薦返利（%）**：邀請人可以從下級的挖礦收益裡分成。
* **鎖倉期（天）**：質押後要等這麼多天才能解押；填 0 表示不鎖倉。

頁面會即時計算總獎勵數量，提交前核對獎勵代幣餘額。

### 4. 核對費用並建立

確認引數後點 `確認建立質押 NFT`，在錢包裡完成獎勵代幣授權並支付部署費和 Gas。部署成功後礦池會立即出現在 [質押 NFT 列表](https://www.gtokentool.com/miningListnft)。

<figure><img src="../.gitbook/assets/mx2-staking-submit.png" alt=""><figcaption><p>核對費用後確認建立質押 NFT</p></figcaption></figure>

## 結果與注意事項

* 使用者在 [質押 NFT 列表](https://www.gtokentool.com/miningListnft) 找到礦池，進入後可以一次質押多個 NFT、解押和領取收益。
* 礦池頁會展示參與人數、總質押量、起止時間、總髮放量、鎖倉時長，以及接受的 NFT 集合和獎勵代幣。
* 所有者在 [礦池管理](https://www.gtokentool.com/mining/info?chainId=56) 裡可以修改專案名稱、簡介、社媒連結和鎖倉時長；獎勵、時長、額度等引數建立後不可修改。
* 質押期間 NFT 由礦池保管，解押時返回同一批 tokenId。

## 常見問題

### Q: 哪些 NFT 能質押？

**A:** 只能是礦池部署時指定的那個集合。礦池頁會顯示集合地址，質押前先核對。

### Q: 一次可以質押幾個 NFT？

**A:** 可以一次選多個。頁面上限取決於你持有的該集合 NFT 數量；每個地址仍受最大/最小質押設定限制。

### Q: 拿回來的還是原來那批 NFT 嗎？

**A:** 是。質押期間 NFT 由礦池合約保管，解押時返回同一批 tokenId。

### Q: 鎖倉期內能解押嗎？

**A:** 不能。鎖倉期從最後一次質押開始計算，到期後才能解押；鎖倉期內仍可領取已產出的獎勵。

### Q: 獎勵池空了會怎樣？

**A:** 還能質押，但不再產生新的收益，需要專案方補充獎勵代幣後才會繼續發放。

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
