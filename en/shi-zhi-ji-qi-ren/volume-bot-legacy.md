---
description: "Volume bot (legacy): the old interface and workflow."
---

# Volume bot (legacy)

> This is the legacy guide for the volume bot. The new version is live; for the current interface and features see [Volume bot](volume-bot.md).

## Volume bot video tutorial

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## Supported chains and swaps

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4(CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## Walkthrough

### 1. Connect your wallet

Volume bot: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Go to the volume bot page, click connect wallet in the top right (choose MetaMask), then select a chain. This walkthrough uses BSC testnet. Make sure the network inside your wallet matches the chain you pick, or you risk unnecessary losses.

<mark style="color:purple;">Non-member fee: 0.0001 BNB per trade. Fees differ by chain; the rate shown on the page applies.</mark> Click "`Unlock membership benefits`" to jump to the membership page.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Connect wallet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Select the chain</p></figcaption></figure>

### 2. Basic configuration

Pick the exchange, enter the token address, and select or type the matching pool type. For PancakeSwap V3 you also pick the pool fee tier.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Set the token details</p></figcaption></figure>

When the settings look right, click "`Check pool`" and confirm the pool details. If the check fails, review the pool settings.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Check the pool</p></figcaption></figure>

### 3. Choose a trading mode and set the parameters

There are four modes: pump, dump, volume boost, and buy low/sell high.

#### Pump mode

* **Buy basis:** amount or quantity (enter the same value on both sides for a fixed value)
* **Interval:** default 8\~15 seconds, adjustable
* **Slippage:** required, set it to suit your needs
* **Advanced settings:** optional
* **Wallet rotation:** sequential or random
* **Target price:** stops the program when the price is reached (<mark style="color:purple;">in pump mode the target price must be above the current price</mark>)
* **gasLimit**_**gasPrice**_**Wallets trade at once:** several wallets buy and sell together (<mark style="color:purple;">pump mode only supports Buy all, and the buy basis must be amount</mark>), and you can set the number of runs (default one)

To trade from several wallets at once, click "`Approve`" first, then "`Buy all`".

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Pump mode settings</p></figcaption></figure>

#### Dump mode

* **Sell basis:** percentage, amount, or quantity (enter the same value on both sides for a fixed value)
* **Interval:** default 8\~15 seconds, adjustable
* **Slippage:** required, set it to suit your needs
* **Advanced settings:** optional
* **Wallet rotation:** sequential or random
* **Target price:** stops the program when the price is reached (<mark style="color:purple;">in dump mode the target price must be below the current price</mark>)
* **gasLimit**_**gasPrice**_**Wallets trade at once:** several wallets buy and sell together (<mark style="color:purple;">dump mode only supports Sell all, and the sell basis must be quantity or percentage</mark>), and you can set the number of runs (default one)

To trade from several wallets at once, click "`Approve`" first, then "`Sell all`".

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Dump mode settings</p></figcaption></figure>

#### Volume boost mode

* **Buy probability:** the sell probability follows from it (40% buy means 60% sell)
* **Buy basis:** amount or quantity (enter the same value on both sides for a fixed value)
* **Sell basis:** percentage, amount, or quantity (enter the same value on both sides for a fixed value)
* **Interval:** default 8\~15 seconds, adjustable
* **Minimum price:** stops the run if the current price falls below it; default 0 (optional)
* **Maximum price:** stops the run if the current price rises above it; default infinity (optional)
* **Slippage:** required, set it to suit your needs
* **Advanced settings:** optional
* **Wallet rotation:** sequential or random
* **gasLimit**_**gasPrice**_**Wallets trade at once:** several wallets buy and sell together (<mark style="color:purple;">not supported in volume boost mode</mark>), and you can set the number of runs (default one)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Volume boost mode settings</p></figcaption></figure>

#### Buy low/sell high mode

* **Buy basis:** amount or quantity (enter the same value on both sides for a fixed value)
* **Sell basis:** percentage, amount, or quantity (enter the same value on both sides for a fixed value)
* **Interval:** default 8\~15 seconds, adjustable
* **Minimum price:** starts buying below this price, putting a floor under the price
* **Maximum price:** starts selling above this price, capping the price
* **Slippage:** required, set it to suit your needs
* **Advanced settings:** optional
* **Wallet rotation:** sequential or random
* **gasLimit**_**gasPrice**_**Wallets trade at once:** several wallets buy and sell together (<mark style="color:purple;">not supported in buy low/sell high mode</mark>), and you can set the number of runs (default one)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Buy low/sell high mode settings</p></figcaption></figure>

### 4. Import wallets

Click "`Import wallet`", enter the wallet private key, and click "`Import`".

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Import wallets</p></figcaption></figure>

Once imported, the list below shows wallet balance, pool token balance, and token balance. If nothing shows, click "Refresh" to pull the latest balances. <mark style="color:purple;">Refresh before every run so a low balance does not fail the trade.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Wallets imported</p></figcaption></figure>

### 5. Start trading

Click "`Start`" to begin trading. If you did not set a target price and did not enable wallets trading at once, you have to click "`Stop`" yourself. Successful trades show a transaction hash. Click the hash to open the block explorer and inspect the trade.

#### Pump mode

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Pump mode trade log</p></figcaption></figure>

Click "`Refresh`" to check whether the buys went through.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Pump mode results</p></figcaption></figure>

#### Dump mode

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Dump mode trade log</p></figcaption></figure>

Click "`Refresh`" to check whether the sells went through.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Dump mode results</p></figcaption></figure>

#### Volume boost mode

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Volume boost mode trade log</p></figcaption></figure>

Click "`Refresh`" to check whether the trades went through.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Volume boost mode results</p></figcaption></figure>

#### Buy low/sell high mode

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Buy low/sell high mode trade log</p></figcaption></figure>

Click "`Refresh`" to check whether the trades went through.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Buy low/sell high mode results</p></figcaption></figure>

### 6. Other tools

#### Generate wallets

Click "`Generate wallets`", enter how many you want, and click "`Confirm`". <mark style="color:purple;">Note: generating wallets overwrites existing ones and they cannot be recovered. Back up the private keys of any wallets you already have.</mark><mark style="color:purple;background-color:purple;">Free to use.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Generate wallets</p></figcaption></figure>

Once they are generated, click "`Export private keys`". <mark style="color:purple;">Make sure the file downloaded in full to avoid unnecessary losses.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Export private keys</p></figcaption></figure>

#### Transfer

Click the `Transfer` button next to a token to send that token from your connected wallet to every wallet. <mark style="color:purple;">Each transfer costs 0.02 BNB, paid by the connected wallet, and members pay half.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Batch transfer</p></figcaption></figure>

A success prompt appears when the transfers go through, and you can also click "`Refresh`" to check them.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Batch transfer complete</p></figcaption></figure>

#### Sell from one wallet

Click the `Sell` button next to a wallet to sell every token in that wallet on its own. <mark style="color:purple;">The fee matches dump mode,</mark><mark style="color:purple;background-color:purple;">and it is free for members.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Sell from one wallet</p></figcaption></figure>

#### Sell everything

Click "`Sell everything`" to sell the tokens in all wallets. <mark style="color:purple;">The fee matches dump mode,</mark><mark style="color:purple;background-color:purple;">and it is free for members.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Sell everything</p></figcaption></figure>

#### Collect

Click the collect button next to a token to sweep that token from every wallet into the address you choose. <mark style="color:purple;background-color:purple;">Free to use.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Batch sweep</p></figcaption></figure>

## FAQ

### Q: Will wallets that buy and sell in bulk be flagged as sandwich bots or bots?

**A:** No. Sandwich bots and trading bots work by front-running blocks, which is easy to spot. Every buy and sell from the volume bot is a normal transaction and will not be flagged as a bot.

### Q: Does the platform ever get your private keys?

**A:** Never. Your private keys are not stored on the platform; everything runs in the front end.

### Q: How many wallets can I import?

**A:** To keep things stable and responsive, import fewer than 100 wallets at a time.

### Q: What are the transfer fees on each chain (members pay half)?

**A:** Transfer fees differ by chain; the rate shown on the page applies.

* Ethereum: 0.002 ETH
* BSC: 0.02 BNB
* Arbitrum: 0.002 ETH
* Base: 0.002 BSAE
* Polygon: 0 POL
* X Layer: 0.05 OKB
* Robinhood: 0.002 ETH

### Q: What are the non-member fees on each chain?

**A:** Non-member fees differ by chain; the rate shown on the page applies.

* Ethereum: 0.00003 ETH
* BSC: 0.0001 BNB
* Arbitrum: 0.00003 ETH
* Base: 0.00003 BSAE
* Polygon: 0.2 POL
* X Layer: 0.001 OKB
* Robinhood: 0.00003 ETH

### Q: What are the common errors?

* Enough gas but not enough pool token

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Enough pool token but not enough gas

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Neither gas nor pool token is sufficient

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest with caution.**
