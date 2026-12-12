---
description: "Run a fixed-price launch with transfer-to-mint, open to every wallet or restricted to Binance AI wallets."
---

# Create a launch (runes / inscriptions)

**[Open the tool](https://www.gtokentool.com/en/createInscription?chainId=56)** <!-- tool-cta -->

A launch (also called runes or inscriptions) is a transfer-to-mint way of issuing a token: the user sends native coin to a contract address and the contract immediately sends tokens back to that address at unit price × number of portions. No approval, no second transaction.

The GTokenTool launch tool puts that into a single form: enter the token address, unit price, tokens per portion, and receiving address, then deploy. Two participation modes are supported, **standard launch** and **Binance AI only**, plus optional caps on total portions and per-address portions.



A **standard launch** is open to any wallet. **Binance AI only** accepts wallets holding a Binance Agent ID: the page only gives you instructions to hand to Binance AI, and it currently works on BNB Chain mainnet and testnet.



## Before you start

1. An EVM wallet ([MetaMask install guide](../fu-zhu-xin-xi/install-metamask.md)) with a little native coin for the deployment fee and gas.
2. The ERC-20 token you want to launch, held in sufficient quantity by the creator wallet:
   * The launch sends tokens out as users mint portions, so the creator has to approve the token for the contract that is about to be deployed.
   * Prepare total portions × tokens per portion; if you do not set a total, prepare at least enough to cover the actual sales.
3. Trading for the token has to be off. Otherwise users can buy in a pool first and dump the tokens they just minted back into it for a profit.
4. Token ownership must not be renounced, or the contract may not be able to distribute tokens.

## Steps

### 1. Connect your wallet and pick a network

Open [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56) and connect your wallet in the top right. The network at the top of the page is the chain this deployment uses; the service fee and available features follow whichever network you pick.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Fill in the launch parameters</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Choose Binance AI only</p></figcaption></figure>

### 2. Fill in the launch parameters

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Enter the token address, price per share, tokens per share, and payout address</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Standard launch or Binance AI only</p></figcaption></figure>

On BNB Chain, you fill in:

* **Token address (priced in BNB):** the contract address of the ERC-20 you are launching. The page reads the name, symbol, and decimals once you enter it.
* **Unit price:** how much BNB a user pays to mint one portion.
* **Tokens per portion:** how many tokens one portion is, using the token's decimals. With 18 decimals, `10000` means 10,000 tokens per portion.
* **Receiving address:** the BNB users pay when minting lands in this address in real time.

### 3. Advanced settings (optional)

Turn on **Advanced: set the total mint supply and the per-address cap** to limit:

* **Total mint supply (shares):** how many shares can be minted in total.
* **Mint cap per address (shares):** the most any one address can mint, so a single address cannot take the whole supply.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Set the total and the per-address cap</p></figcaption></figure>

### 4. Check the fees and create

The bottom of the page shows:

* **Deployment service fee:** priced in the current chain's coin; the page shows the amount.
* **Platform fee:** 2% of launch sales.
* **Tokens you need for the launch:** calculated from the total portions and tokens per portion.

When it all checks out, click `Create` and pay the deployment fee and gas in your wallet. Minting opens as soon as the deployment succeeds.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Check the deployment fee, submit, and confirm in your wallet</p></figcaption></figure>

## Results and notes

* Every launch has its own detail page, so you can send the link straight to users.
* [My launches](https://www.gtokentool.com/createInscription/list?chainId=56) shows sales progress, and you can `Turn minting off` or `Turn minting on` at any time. Closing stops new mints; tokens already issued are unaffected.
* Every project appears in the [launch list](https://www.gtokentool.com/fwlist), where users can search by token address.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>Manage minting status in My launches</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>Launch list</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>The launch page users see</p></figcaption></figure>

## FAQ

### Q: Are a launch, runes, and inscriptions the same thing?

**A:** On this platform they are one product: a fixed unit price, transfer-to-mint sale. The page calls it a launch; long-time users often call it runes or inscriptions.

### Q: Does the money users pay pass through the platform?

**A:** No. The native coin users pay when minting goes straight to the receiving address you set, and the platform only takes a 2% fee on sales.

### Q: Can I change the unit price, tokens per portion, or total after creating?

**A:** No. Those parameters live in the contract, so after creating you can only open or close minting. To change them you have to create a new launch.

### Q: Why does trading have to be off?

**A:** The launch contract issues tokens at a fixed unit price. If the token already trades in a pool, users can buy there first and then join the launch, or dump the tokens they just minted back into the pool for a profit, which makes the launch price meaningless.

### Q: What is the difference between a standard launch and Binance AI only?

**A:** With a standard launch any wallet can take part by sending a transfer. Binance AI only accepts wallets holding a Binance Agent ID at the contract level; the page just gives you instructions to hand to Binance AI and shows no direct mint button.

### Q: What usually makes creation fail?

**A:** The usual causes are not enough native coin for the deployment fee, insufficient token balance or approval, trading still enabled for the token, or an address that is not an ERC-20 contract. The page lists the reason before you submit.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
