---
hidden: true
---

# 節點的使用

## 請求地址

[https://bundle.gtokentool.com/](https://bundle.gtokentool.com/apikey)(你的ApiKey)

## 請求引數

我們簡化了請求載體，使用捆綁交易只需要傳遞兩個引數，非常簡單，也讓請求更加迅速。

txs中最多包含有50條交易後設資料

maxBlockNumber最多設定為當前區塊的後100個區塊，不能小於當前區塊

| 引數             | 必選 | 格式        | 示例                        | 備註                |
| -------------- | -- | --------- | ------------------------- | ----------------- |
| txs            | 是  | \[]string | \[ "0xf84a......e54284" ] | raw tx 簽過名的交易的後設資料 |
| maxBlockNumber | 是  | uint64    | 39177941                  | 該 bundle 有效的最大區塊號 |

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

異常

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low: address 0x9Abae1b279A4Be25AEaE49a33e807cDd3cCFFa0C, tx: 0 state: 45"}}
```

如有不明白或者不清楚的地方，請加入官方電報群：[**https://t.me/gtokentool**](https://t.me/gtokentool)
