---
hidden: true
---

# Using the node

## Request URL

[https://bundle.gtokentool.com/](https://bundle.gtokentool.com/apikey)(your API key)

## Request parameters

We kept the request payload minimal: a bundled transaction needs only two parameters, which keeps calls simple and fast.

`txs` holds up to 50 transaction payloads.

`maxBlockNumber` can be at most 100 blocks past the current block, and never lower than the current block.

| Parameter      | Required | Format    | Example                   | Notes                                     |
| -------------- | -------- | --------- | ------------------------- | ----------------------------------------- |
| txs            | Yes      | \[]string | \[ "0xf84a......e54284" ] | Raw signed transaction data               |
| maxBlockNumber | Yes      | uint64    | 39177941                  | Highest block number this bundle is valid |

### Example request <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
curl -X POST -H "Content-Type: application/json" --data '{
	"txs": ["0xf84a8080808080808193a0437a5584216e68d1ff5bd7803161865e058f9bf4637fd1391213eac03ae64444a00df12bffe475d5dd8cc1544b72ee280471f1dcb5173827ba41eb25cfc3e54284"],
	"maxBlockNumber": 39177941,
}'<ETH_NODE_URL>
```

### Example response <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Normal**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Error**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low: address 0x9Abae1b279A4Be25AEaE49a33e807cDd3cCFFa0C, tx: 0 state: 45"}}
```

If anything is unclear, join the official Telegram group: [**https://t.me/gtokentool**](https://t.me/gtokentool)
