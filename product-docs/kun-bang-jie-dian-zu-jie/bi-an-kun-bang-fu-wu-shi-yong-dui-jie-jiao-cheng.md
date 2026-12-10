---
---

# 幣安捆綁服務使用對接教程

GTokenTool實現了與Solana的Jito類似的服務，只需要加入小費，就可以捆綁並防止夾子機器人，單筆雜湊僅需0.001 BNB，以下是具體使用教程。

## 請求引數

我們簡化了請求載體，使用捆綁交易只需要傳遞兩個引數，非常簡單，也讓請求更加迅速。

txs中最多包含有50條交易後設資料。

maxBlockNumber最多設定為當前區塊的後100個區塊，不能小於當前區塊。

請求地址：https://bundle.gtokentool.com/sendBundleWithoutKey

| 引數             | 必選 | 格式        | 示例                        | 備註                                                                                                                                                 |
| -------------- | -- | --------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | 是  | \[]string | \[ "0xf84a......e54284" ] | <p>raw tx 簽過名的交易的後設資料<br><mark style="color:red;">注：第一條raw tx,需要給我們的地址轉賬，每筆交易價格為0.001BNB，收費地址：</mark>0x3Dc20503e9E423201685AeE8687c94b6C4f8D846</p> |
| maxBlockNumber | 是  | uint64    | 39177941                  | 該 bundle 有效的最大區塊號                                                                                                                                  |

### 請求示例 <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
curl -X POST -H "Content-Type: application/json" --data '{
	"txs": ["0xf84a8080808080808193a0437a5584216e68d1ff5bd7803161865e058f9bf4637fd1391213eac03ae64444a00df12bffe475d5dd8cc1544b72ee280471f1dcb5173827ba41eb25cfc3e54284"],
	"maxBlockNumber": 39177941,
}'<ETH_NODE_URL>
```

### 返回示例 <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**正常**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**異常**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low: address 0x9Abae1b279A4Be25AEaE49a33e807cDd3cCFFa0C, tx: 0 state: 45"}}
```

1.常見問題：提示nonce too low

原因：單個地址使用多個繫結服務（如授權和買入一起），需要有不同的nonce。

### 🤝 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **🐦 Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **📚 官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **💻 開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> ⚠️ 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
