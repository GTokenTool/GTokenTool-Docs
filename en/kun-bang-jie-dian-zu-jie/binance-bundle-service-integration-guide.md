---
---

# Binance bundle service integration guide

GTokenTool runs a service similar to Jito on Solana: add a tip and your transactions are bundled and shielded from sandwich bots, at 0.001 BNB per transaction hash. Here is how to use it.

## Request parameters

We kept the request payload minimal: a bundled transaction needs only two parameters, which keeps calls simple and fast.

`txs` holds up to 50 transaction payloads.

`maxBlockNumber` can be at most 100 blocks past the current block, and never lower than the current block.

Request URL: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Required | Format    | Example                   | Notes                                                                                                                                                                                                                                   |
| -------------- | -------- | --------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Yes      | \[]string | \[ "0xf84a......e54284" ] | <p>Raw signed transaction data<br><mark style="color:red;">Note: the first raw tx has to transfer to our address, at 0.001 BNB per transaction. Fee address:</mark>0x3Dc20503e9E423201685AeE8687c94b6C4f8D846</p> |
| maxBlockNumber | Yes      | uint64    | 39177941                  | Highest block number this bundle is valid                                                                                                                                                                                              |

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

1. Common issue: `nonce too low`

Cause: one address sending through several bundle services (an approval and a buy together, for example) needs a different nonce for each.

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the Gitbook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
