---
description: "Overview of sell all: how to pick between FOUR.MEME, PancakeSwap V2, and PancakeSwap V3, plus fees and private key safety."
---

# Sell all (FOUR / V2 / V3)

**[Open the tool](https://www.gtokentool.com/en/FourSell?chainId=56)** <!-- tool-cta -->

Sell all uses a single entry point, with the DEX set to **FOUR.MEME bonding curve**, **SWAP(V2)**, or **SWAP(V3)**. Import several wallets, give each one its own sell amount, and the approvals, sells, and service fee are submitted together in the same block as far as possible, so one large sell doesn't dump on the price.

Which option you pick depends on where the token's liquidity sits right now. The step-by-step detail is split across these three pages:

* [Sell all on FOUR](../kun-bang-zhuan-qu/four-sell-all.md): the token is still on the FOUR.MEME bonding curve.
* [Sell all on PancakeSwap V2](../kun-bang-zhuan-qu/pancakeswap-v2-sell-all.md): the token is in a V2 standard pool.
* [Sell all on PancakeSwap V3](../kun-bang-zhuan-qu/pancakeswap-v3-sell-all.md): the token is in a V3 concentrated liquidity pool, so you also pick a fee tier.

## Before you start

1. A computer or a phone.
2. A BSC wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)).
3. The address of the token you want to sell, and which DEX holds it: FOUR, V2, or V3.
4. V2/V3 need the quote token; V3 also needs the fee tier (0.01% / 0.05% / 0.25% / 1%).
5. The private keys of the wallets holding the token, with about 0.001 BNB of gas left in each.
6. Service fee: 0.008 BNB per address for 10 addresses or fewer; above 10, every address drops to 0.005 BNB. The first wallet pays it all.

## Steps

### 1. Work out which pool holds the token

* Still on the FOUR.MEME bonding curve: use FOUR.
* Graduated to PancakeSwap V2: use SWAP(V2).
* In a V3 concentrated liquidity pool: use SWAP(V3) and match the fee tier.

The wrong DEX won't return a quote.

### 2. Open the sell-all page and pick a DEX

Open [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56) and check that the network in the top right is **BNB Chain**. The page needs no wallet connection.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>The sell-all page: check BNB Chain in the top right</p></figcaption></figure>

Under DEX, click the matching option: FOUR.MEME, SWAP(V2), or SWAP(V3).

### 3. Enter the token, quote token, and slippage

* Enter the token contract address and check the name, ticker, and decimals.
* For V2/V3, choose the quote token; for V3, also choose the fee tier.
* Set slippage: the quote for each wallet's actual sell amount is discounted to give a minimum proceeds figure. Too tight and the sell fails easily; too loose and you may accept a poor price.

### 4. Import or generate wallets

Click Generate wallets or Import wallets:

* **Generate wallets**: enter a count and generate. Wallets are encrypted and kept in your browser; export the private keys right away as a backup.
* **Import wallets**: paste one private key per line.

Keep at least 0.001 BNB in each wallet for gas.

### 5. Fill in the sell amount row by row

In the Sell amount column, enter an amount for every wallet:

* Same amount: type one figure under Same sell amount for all and click Apply to all.
* Selling everything: click Max on that row.
* Every row needs a value; empty rows get called out by name.

### 6. Click "Sell all at once"

The page fetches quotes → fetches nonces → simulates the whole batch → signs locally → submits the bundle → waits for inclusion. If any transaction fails simulation, it stops before signing and spends nothing.

On success, Status shows **Confirmed**, and the page lists each wallet's approval, sell, and service fee; click Block explorer next to a hash to check it.

## Results and notes

* Selling from many addresses in one block softens the price impact of a large single sell. It reduces the impact; it doesn't guarantee the best price.
* The service fee is tiered by address and paid by the first wallet; keep extra gas in every wallet.
* Private keys are signed locally only and never sent to a server. Use dedicated fresh wallets and rotate them after selling.
* If simulation fails, nothing goes on-chain and no service fee is charged; fix the balance, approval, or quote problem the page points at first.
* Up to 46 wallets. The page supports mainnet and testnet; rely on mainnet for real operations.

## FAQ

### Q: FOUR, V2, or V3?

**A:** Look at where the liquidity is. Still on the FOUR bonding curve, pick FOUR; graduated to PancakeSwap V2, pick SWAP(V2); in a V3 concentrated liquidity pool, pick SWAP(V3).

### Q: How do I find the V3 fee tier?

**A:** Open the token's pool on PancakeSwap and note the fee (0.01% / 0.05% / 0.25% / 1%), then pick the same tier on the page. The usual symptom of picking wrong is that no quote loads.

### Q: How is the service fee calculated?

**A:** 0.008 BNB per address for 10 addresses or fewer; above 10, every address drops to 0.005 BNB. The first wallet pays it all, and every wallet keeps about 0.001 BNB for gas.

### Q: Are private keys safe?

**A:** Private keys are signed locally and never sent to a server. Use dedicated fresh wallets and rotate them after selling.

### Q: Why is there an approval transaction?

**A:** If a wallet hasn't approved the token to the relevant router before, the system approves it first and then sells. Both transactions show in the results list.

## Connect with GTokenTool

* **Telegram community:** [Join the official group](https://t.me/gtokentool)
* **Twitter (X):** [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs:** [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code:** [Visit the GitHub repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials:** [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool may change, update, or withdraw this notice at any time at its sole discretion and for any reason, without prior notice.
>
> The information above is for reference only. GTokenTool does not recommend or guarantee any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries substantial risk. **Invest with caution.**
