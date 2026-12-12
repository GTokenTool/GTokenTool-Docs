---
description: Send starting funds in batches through several relay wallets with randomized amounts and timing, so the transfers are not directly linked.
---

# Private transfer

**[Open the tool](https://www.gtokentool.com/en/wallet/distribute?chainId=56)** <!-- tool-cta -->

Private transfer sends starting funds from one funded address to a batch of new wallets, but not directly. The money passes through a number of relay addresses, with amounts and intervals randomized and a separate transaction for every address, so it no longer looks like one transfer fanning out to a pile of wallets.

Three steps: generate relay wallets, send the funds, then watch the progress.

## Before you start

1. An EVM wallet tools page: [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. The private key of the funding wallet, with enough BNB in it to cover the amount sent, the service fee, and the gas for every hop.
3. The addresses that will receive the starting funds.
4. How many relays: 1–5 is typical. Use more for large amounts if you want to be safer, but every extra relay means another gas payment and more waiting.

## Steps

### 1. Generate relay wallets

In STEP 01, set the number of relays, then click **Generate 1 relay** or generate the full count. Relay wallets are created locally, so you do not need to prepare anything else.

<figure><img src="../../.gitbook/assets/en-ft-distribute-step1.png" alt=""><figcaption><p>STEP 01: set the number of relays and generate them</p></figcaption></figure>

The page then shows a seed phrase. Once you have saved it offline, tick **I have saved the seed phrase** and continue.

<figure><img src="../../.gitbook/assets/en-ft-distribute-seed.png" alt=""><figcaption><p>Save the seed phrase after the relay wallets are generated</p></figcaption></figure>

### 2. Send the funds

In STEP 02, fill in:

* **Funding wallet private key**: the address that currently holds the money.
* **Amount to send**: how much to move out of this wallet. **Send all** empties it.
* **Destination address**: the wallet or exchange deposit address that receives the funds at the end.

The page shows the relay gas, the service fee, the funding wallet gas, and the amount that will arrive.

<figure><img src="../../.gitbook/assets/en-ft-distribute-step2.png" alt=""><figcaption><p>STEP 02: funding wallet, amount, and destination address</p></figcaption></figure>

### 3. Watch the progress

Click **Start sending** and confirm each transaction as prompted. STEP 03 shows the progress and transaction status of every hop.

## Results and notes

* Each additional relay address costs 0.0001 BNB, with gas for each hop on top; on other chains it is 0.0001 of the native coin.
* More relays make the chain of transfers harder to piece together, but slower and more expensive. 1–5 is usually enough.
* It only weakens the direct-transfer link. Nothing on-chain is truly anonymous, and timing and amount patterns can still be analyzed.
* Store the relay seed phrase offline. If it is lost, an interrupted run may not be resumable and funds can be left sitting in the relay addresses.

## FAQ

### Q: Is it completely untraceable?

**A:** No. It removes the most obvious direct-transfer link, but on-chain analysis can still cluster addresses on other patterns.

### Q: How many layers of relays do I need?

**A:** One layer is enough by default: funds go to the relays first, then out to the destinations. More layers are slower and more expensive.

### Q: How is the fee calculated?

**A:** 0.0001 BNB for each additional relay address, plus gas for every hop; on other chains, 0.0001 of the native coin.

### Q: What if I lose the seed phrase?

**A:** An interrupted run may not be resumable and funds can get stuck in the relay addresses. Save it offline right after generating; do not leave it in the browser only.

## Connect with GTokenTool

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
