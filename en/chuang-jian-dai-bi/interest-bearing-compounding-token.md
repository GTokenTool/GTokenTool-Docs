---
description: "Interest-bearing (compounding) token: balances compound at a daily rate, 0.05 BNB to deploy on BSC"
---

# Interest-bearing (compounding) token

**[Open the tool](https://www.gtokentool.com/en/tokenfactory?chainId=56)** <!-- tool-cta -->

An interest-bearing (compounding) token grows every balance at a daily rate for a set period: balances rise over time, then stop at their final value when the period ends and do not fall back to the principal.

## Video tutorial

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

It suits projects with a clear long-term holding incentive. You can set the compounding parameters at deployment, or leave them off and add them later in the token console; once compounding starts the parameters lock.

## Before you start

1. An EVM wallet: MetaMask or any browser wallet that supports your target network. For setup, see [Install MetaMask](../fu-zhu-xin-xi/install-metamask.md).
2. Cost: the platform deployment fee for an interest-bearing token on BSC is **0.05 BNB**; on other networks, go by the create page. Gas is extra.
3. Token details: name, symbol, decimals (18 by default), and total supply. Decimals and supply cannot be changed once on-chain.
4. Marketing wallet: the address that receives the marketing fee. Click **Use current wallet** to fill it in.
5. Compounding parameters: daily rate, start time, and number of days. With compounding off, the token earns no interest after deployment.

## Steps

### 1. Pick a network and connect your wallet

Open the token creation page at [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pick the network from the menu at the top, click **Connect wallet** in the top right, and choose **Injected** (a browser extension wallet such as MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pick the network from the menu at the top</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting a wallet</p></figcaption></figure>

### 2. Select interest-bearing and fill in the basics

Under **Choose a token type**, click **Interest-bearing (compounding) token**, then enter the token name, symbol, decimals, total supply, and marketing wallet address.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Select Interest-bearing (compounding) token and fill in the basics</p></figcaption></figure>

### 3. Set compounding and fees

Under **Options**, turn on **Compounding settings** and enter the daily rate, start time, and number of days. When the period ends, balances stop growing and hold their final value.

Then set the buy and sell tax, marketing and liquidity, and other parameters as needed. Compounding tokens have more complex trading logic and use more gas than a standard token.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Set the compounding settings and fees under Options</p></figcaption></figure>

### 4. Check the fee and deploy

Confirm the **platform deployment fee** is **0.05 BNB**; the wallet network fee is charged separately. Click **Create token**, check the network, platform fee, and gas in your wallet, confirm, and wait for the transaction to land.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Check the platform fee, then click Create token</p></figcaption></figure>

### 5. After deployment

The page shows the contract address and a **Token management** entry. To make the token tradable you still need to add liquidity with the pool tool.

## Results and notes

* You can change the parameters until compounding starts; once it starts they lock.
* Turning compounding off only stops interest, and you can turn it back on later.
* When the period ends, balances stop growing and hold their final value; they do not fall back to the principal.
* If compounding is off at deployment, you can add the settings later in the token console.
* Compounding contracts use more gas, so they are a poor fit for heavy trading on expensive chains.

## FAQ

### Q: Can I change the rate after compounding starts

**A:** No. You can change it before compounding starts; after that the parameters lock.

### Q: What happens if I turn compounding off

**A:** Interest simply stops accruing and balances hold their current value. You can turn it back on later.

### Q: What happens when the period ends

**A:** Growth stops, balances keep their final value, and they do not fall back to the principal.

### Q: Can the token be traded right after creation

**A:** No. Add liquidity with the pool tool first; only then can the token be bought and sold.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**

