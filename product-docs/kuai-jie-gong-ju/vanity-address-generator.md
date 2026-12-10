---
description: 合約靚號工具：掃 CREATE2 salt，讓合約地址帶指定前後綴，部署前檢視結果
---

# 合約靚號工具

提示：請先安裝小狐狸錢包外掛，教程：[https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/metamask-installation)

## 準備事項

* 準備部署合約的錢包地址和工廠引數（以頁面顯示為準）。
* 想好要的地址字首或字尾。
* 靚號掃描在本地計算，不收費。

## 操作步驟

### 1. 進入工具並連線錢包

開啟 [合約靚號工具](https://gtokentool.com/tool/vanity?chainId=56)，連線錢包並確認網路。

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>連線錢包後進入合約靚號工具</p></figcaption></figure>

### 2. 設定前後綴並掃描

填寫想要的地址字首或字尾，點開始掃描；掃描在本地計算，不收費。

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. 複製 Bytecode 部署

掃到滿意地址後複製頁面給出的 Bytecode，到部署工具裡使用（部署仍需付 Gas）。

## 結果與注意事項

* 工具會掃描 CREATE2 salt，生成帶指定字首/字尾的合約地址；隻影響地址，不改變合約邏輯。
* 掃描在本地計算，不收平臺費；條件越長，掃描時間越久。
* 找到結果後，把 salt / 地址填回對應的合約建立頁面再部署。
* 條件太長掃不到時，縮短字首/字尾或換一組條件再試。

## 常見問題

### Q: 靚號工具收費嗎？

**A:** 免費，只消耗本地計算。

### Q: 字首和字尾都能設嗎？

**A:** 以頁面支援的欄位為準；條件越長，掃描越久。

### Q: 生成後怎麼用？

**A:** 把 salt / 地址結果填回對應的合約建立頁面。

### Q: 一定能掃到嗎？

**A:** 條件越長越難，掃不到可以縮短字首/字尾或換條件。
