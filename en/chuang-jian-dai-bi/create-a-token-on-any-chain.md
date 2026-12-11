---
description: "Create a token on any EVM chain: your wallet deploys the bytecode directly, which works for new and less common chains the main site does not list"
---

# Create a token on any chain

The create page on the main site only lists common networks. If your target chain is not there, use [token.gtokentool.com](https://token.gtokentool.com/): it skips the platform contract and hands the bytecode straight to your wallet, so any EVM chain your wallet can switch to works.

## How it differs from the main create page

| | Create on any chain | Main create page |
| --- | --- | --- |
| Supported networks | Any EVM chain your wallet can switch to | The common chains the main site lists |
| Token modes | Standard token, tax token | 7 token types |
| Deployment | Bytecode deployed straight from your wallet | Deployed through the platform page |
| Best for | New chains, less common chains, testnets | Everyday projects on common chains |

## Before you start

1. An EVM wallet with the target network's RPC and chainId added.
2. The target network's native coin, to cover the deployment fee and gas. The FEE at the top of the page shows the deployment fee, and appears once a wallet is connected.
3. Token details: name, symbol, decimals (18 by default), total supply, and owner address.

## Steps

### 1. Open the page and connect your wallet

Open [token.gtokentool.com](https://token.gtokentool.com/), click **Connect wallet** in the top right, and switch your wallet to the network you want to deploy on. **NETWORK** at the top of the page shows where your wallet is.
<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>After connecting, the address shows at the top, with the FEE and NETWORK rows above the create section</p></figcaption></figure>


### 2. Choose a token mode

- **Standard token**: just name, symbol, decimals, supply, and owner. A clean contract.
- **Tax token**: adds a marketing fee, a burn fee, and a marketing wallet on top of the standard token.
<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>Choosing Tax token adds marketing fee, burn fee, and a marketing wallet</p></figcaption></figure>


### 3. Fill in the token details

Enter the token name, symbol, decimals, total supply, and owner address. If you chose tax token, also set the marketing fee, burn fee, and the marketing wallet that receives the fee.

**Source and constructor parameters** is collapsed by default; expand it only if you want to configure those too.
<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Enter the token name, symbol, decimals, total supply, and owner address</p></figcaption></figure>


### 4. Check the fee and deploy

The FEE area shows the deployment fee for this deployment; gas is charged separately. When the details look right, click **Create token**, check the network and amount in your wallet popup, then confirm.
<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>After deploying, you can renounce contract ownership under Token tools</p></figcaption></figure>


## After deployment

1. Copy the contract address and check the token name and total supply on a block explorer for that network.
2. Import the token in your wallet manually: paste the contract address before the balance shows.
3. To get an icon in tracking tools, submit your details following [Add a logo to your token](../how-do-i-add-a-logo-to-my-token.md).
4. Enter the token address under **Token tools** at the bottom of the page to renounce ownership of the contract.
5. Before trading, create liquidity first: see [Liquidity and pools](../evm/liquidity/README.md).

## Results and notes

* After the page returns a transaction, deployment is done once the contract address shows up on the block explorer for that network.
* FEE is the platform deployment fee; the network charges gas on top. FEE differs per chain, so go by what the page shows.
* Name, symbol, decimals, and total supply are fixed once they are written to the contract.
* Renouncing ownership cannot be undone, so do it only when you are sure you will not make more changes.
* Creating the token is step one; before it can trade you still need to create a pool and add liquidity.

## FAQ

### Q: Which chains can I use

**A:** Any EVM network your wallet can add and switch to, including new and less common chains the main site does not list. Non-EVM chains (Solana, TON, Sui, Tron) are not on this page; use their own sites.

### Q: How is this different from the main create page

**A:** The main site is organized around its listed networks and the 7 token types, and deployment goes through the platform page. This page has only two modes, standard token and tax token, and your wallet deploys the bytecode directly, which suits new chains better.

### Q: What does it cost

**A:** The FEE area on the page shows the deployment fee, and what you see after connecting a wallet is the amount that applies; the network charges gas separately.

### Q: Can I change the name or supply after deploying

No. Name, symbol, decimals, and total supply cannot be changed once they are in the contract, so check them before you submit.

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
