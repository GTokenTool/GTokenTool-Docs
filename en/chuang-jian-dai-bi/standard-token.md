---
description: "Standard token creation: pick a network, connect your wallet, enter the name and total supply, deploy. The contract has no trading tax."
---

# Standard token

**[Open the tool](https://www.gtokentool.com/en/tokenfactory?chainId=56)** <!-- tool-cta -->

Standard token is the type most projects use: a clean contract with no trading tax and no extra mechanics that works in wallets, DEXes, and block explorers as soon as it is deployed. It runs on 14 EVM networks, and the form and steps are identical everywhere; only the token standard and the platform deployment fee change.

## Video tutorial

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

If you want a trading tax or dividends, start with [Token types](token-types.md). For the network list and fees, see [Multi-chain token creation](../evm/start/multi-chain-support.md).

## Before you start

1. An EVM wallet: MetaMask or any browser wallet that supports your target network. For setup, see [Install MetaMask](../fu-zhu-xin-xi/install-metamask.md).
2. The native coin of your target network, to pay the platform deployment fee and gas. BNB on BSC, ETH on Ethereum / Base / Arbitrum, each chain's own coin elsewhere.
3. Token details: name, symbol, decimals (0-18, 18 by default), and total supply. Decimals and supply cannot be changed once on-chain.
4. Owner address: defaults to the connected wallet, but you can enter another address, and that address becomes the token owner.
5. Contract address: the page shows a default address before you deploy. If you want something easier to remember, swap in a vanity address first.

## Steps

### 1. Pick a network and connect your wallet

Open the [create token page](https://www.gtokentool.com/tokenfactory?chainId=56) and choose the network you want to deploy on from the menu at the top, or add `?chainId=` to the URL to open that network directly.

Click **Connect wallet** in the top right, choose **Injected** in the popup (a browser extension wallet such as MetaMask), and make sure your wallet is on the same network as the page.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pick the network from the menu at the top</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting a wallet</p></figcaption></figure>

### 2. Select standard token and fill in the details

Under **Choose a token type**, click **Standard token**, then fill in the basics:

* **Token name**: the full name shown in wallets and trackers, for example `GToken Demo`.
* **Token symbol**: the short ticker, for example `GTD`, usually 3-5 uppercase letters.
* **Decimals**: number of decimal places, 18 by default and the most compatible choice.
* **Total supply**: minted once to the owner address at deployment.
* **Owner address**: defaults to the connected wallet, or enter another address.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Fill in the token details</p></figcaption></figure>

### 3. Check the fee and deploy

Scroll down to the **Deploy** section:

* **Contract address** is already generated and ready to use. For something easier to remember, click **Want a vanity address?** and pick one.
* Check that the **platform deployment fee** matches the network you selected. The wallet network fee is charged separately, as shown when you sign.

Click **Create token**, then check the network, platform fee, and gas in your wallet, confirm, and wait for the transaction to land. If no wallet is connected, the button prompts you to connect first.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Check the platform fee, then click Create token</p></figcaption></figure>

### 4. After deployment

Once the transaction confirms, the page shows the new contract address and a **Token management** entry point, where renaming, minting more, and other management happen later.

Copy the contract address and search it on a block explorer for that network to see the token and the deployment transaction. The token does not show up in your wallet automatically; add it with **Add token / Import token** and paste the contract address.

## Results and notes

* Deployment is done when the page shows a contract address and the block explorer for that network can find it.
* The platform fee depends on the network and token type, and gas is on top. The exact amount is on your wallet confirmation screen.
* Name, symbol, decimals, supply, and contract address cannot be changed once on-chain, so check them before you submit.
* A failed deployment costs no platform fee: bad parameters are caught before you sign, and no transaction is sent.
* Creating the token is step one. To make it tradable you still have to create a pool and add liquidity yourself.

## FAQ

### Q: How much does a standard token cost on BSC

**A:** A 0.05 BNB platform fee plus gas; your wallet confirmation shows the total. For fees on other networks, see [Multi-chain token creation](../evm/start/multi-chain-support.md).

### Q: What should I enter for decimals and total supply

**A:** 18 decimals for almost every token, which keeps wallets, DEXes, and exchanges happy. Set the supply to whatever your plan calls for. Neither can change after deployment.

### Q: Am I charged the platform fee if deployment fails

**A:** No. Bad parameters are caught before you sign, and no transaction is sent.

### Q: Can I trade the token right after creating it

**A:** No. Deploying the contract is all you have done; trading needs a liquidity pool on a DEX.

### Q: How do I add a logo or open source the contract

**A:** For a logo, see [Add a logo to your token](../how-do-i-add-a-logo-to-my-token.md). For source verification, see [Open source](open-sourcing-your-contract.md).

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

