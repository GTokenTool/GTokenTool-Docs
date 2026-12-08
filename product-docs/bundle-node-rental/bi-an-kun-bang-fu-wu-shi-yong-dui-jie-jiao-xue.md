---
description: 對接 GTokenTool 的幣安／BSC 捆綁 API——類似 Solana Jito，透過小費進行防夾子捆綁，單筆哈希僅需 0.001 BNB。
icon: book
---

# 幣安捆綁服務使用對接教學

GTokenTool 實作了與 Solana 的 Jito 類似的服務，只要加入小費，就可以捆綁並協助防範夾子機器人，單筆哈希僅需 0.001 BNB，以下是具體使用教學。

## 請求參數

我們簡化了請求載體，使用捆綁交易只需要傳遞兩個參數，非常簡單，也能讓請求更迅速。

`txs` 中最多可包含 50 筆交易元資料。

`maxBlockNumber` 最多可設為目前區塊之後的 100 個區塊，且不能小於目前區塊。

請求地址：https://bundle.gtokentool.com/sendBundleWithoutKey

| 參數             | 必選 | 格式        | 範例                        | 備註                                                                                                          |
| -------------- | -- | --------- | ------------------------- | ----------------------------------------------------------------------------------------------------------- |
| txs            | 是  | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | 已簽名 raw tx 的交易元資料 注：第一筆 raw tx 需要向我們的地址轉帳，每筆交易價格為 0.001 BNB，收費地址：0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | 是  | uint64    | 39177941                  | 該 bundle 有效的最大區塊號                                                                                           |

### 請求範例 <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

請以 `Content-Type: application/json` 將此 JSON 發送到上方請求地址。

### 回傳範例 <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**正常**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**異常**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.常見問題：提示 nonce too low

原因：單一地址同時使用多個綁定服務（例如授權與買入一起），需要使用不同的 nonce。

### 🤝 連結 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram 社群**：[點擊加入官方群組](https://t.me/gtokentool)
* **🐦 Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **📚 官方文件**：[查看 GitBook 文件](https://docs.gtokentool.com/)
* **💻 開原始碼**：[造訪 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 影片教學**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> ⚠️ 風險提示與免責聲明
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平台上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
