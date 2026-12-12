---
description: "Relay transfer on Sui: route funds through layers of new wallets to break the on-chain link."
---

# Relay transfer on Sui

**[Open the tool](https://sui.gtokentool.com/en/batchTool/batchTransfer/relay)** <!-- tool-cta -->

The relay transfer mode in GTokenTool's batch tools moves SUI out of a source wallet in stages through **layers of new wallets** until it reaches the final address, so the final address is never directly tied to the source. Relays handle SUI only, and the hop count can be set from 1 to 500.

The fee depends on the number of relay addresses and hops (the page example: about 10 SUI per 100 relay addresses), and every hop needs network gas on top. The amount that arrives is lower than the amount you enter; go by the page estimate.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup and usage](sui-wallet-setup-and-usage.md).
2. A connected source wallet, or the source wallet's private key.
3. Enough SUI: the amount, the service fee, and gas for every hop.
4. The final destination address.

## Steps

### 1. Open the relay transfer page

Relay transfer: [https://sui.gtokentool.com/en/batchTool/batchTransfer/relay](https://sui.gtokentool.com/en/batchTool/batchTransfer/relay)

Check that the network in the top right is **Mainnet**; you can also switch over from the **This module** panel on the right. The page runs in three stages: generate, review, relay.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connect wallet in the top right"><figcaption><p>Main network and Connect in the top right</p></figcaption></figure>

### 2. Choose the source and token

* **Source**: **Wallet** (a connected wallet) or **Private key**.
* **Token**: relays support SUI only.

### 3. Enter the amount and the number of hops

* **Amount**: how much goes into the first relay wallet.
* **Hops**: pick 10 / 50 / 100 / 200 / 500, or enter your own (1–500). More hops mean more time and more gas.

### 4. Enter the final address and check the estimate

Enter the final destination address (the one that receives the remaining SUI). The page shows an estimate:

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Relay settings and estimate"><figcaption><p>Set up the relay: source, amount, relay count, final recipient and the estimate</p></figcaption></figure>

* **Service fee**: based on relay addresses and hops.
* **Gas deducted**: the actual gas used on-chain.
* **Maximum received**: what arrives after actual gas is taken off on each hop.

### 5. Generate the relay addresses and relay step by step

Click **Generate relay addresses**; the browser creates the relay wallets locally. Export and store the relay wallet private keys before you start relaying, then sign each stage as the page prompts.

## Results and notes

* Every hop takes real gas, so the final amount is lower than what you entered; more hops mean more gas.
* Relay wallets are generated locally. Export and save their private keys before you start, or they cannot be recovered.
* The fee depends on relay addresses and hops (the page example: about 10 SUI per 100 relay addresses); go by the page estimate.
* SUI only. If the source wallet runs low partway through, the relay can fail.

## FAQ

### Q: How is the relay charged?

**A:** Per relay address and hop (about 10 SUI per 100 relay addresses), plus network gas reserved for every hop. What finally arrives is lower than the amount you enter.

### Q: Do I need to keep the relay wallet private keys?

**A:** Yes. Relay wallets are generated in the browser, so export and store the keys before you start.

### Q: Can I change the number of hops?

**A:** Yes, 1–500 hops; more hops take longer and cost more gas.

## Connect with GTokenTool

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
