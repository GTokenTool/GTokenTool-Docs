---
description: Send SOL through several locally generated relay addresses; the service fee is 0.0001 SOL per relay address.
---

# SOL relay transfer

**[Open the tool](https://sol.gtokentool.com/en/walletManagement/relayTransfer)** <!-- tool-cta -->

GTokenTool's **relay transfer** (it sits in the **Batch tools** section of the sidebar) sends SOL from a paying wallet through several locally generated relay addresses before it reaches the final recipient. Useful when you want to break a direct link between payer and recipient.

The service fee is **0.0001 SOL per relay address**. There's also a base network fee of about **0.000005 SOL** per hop, plus an optional Jito tip (0.0001 by default, or fast 0.0003, faster 0.0008, or your own value). What arrives is roughly: the amount you enter, minus the service fee times the number of relays, minus the base fee per hop, minus the Jito tip per hop.

## Before you start

1. A Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), or the paying private key.
2. The final recipient address. Check it more than once, and never copy it from a "recent transfers" entry you don't recognize.
3. Enough SOL in the paying wallet to cover the principal, the service fee, network fees, and the Jito tip.
4. Set the network to **Mainnet**. The screenshots here may not show a live connection; pick mainnet when you run it.

## Steps

### 1. Open relay transfer and choose where the payment comes from

Open [https://sol.gtokentool.com/en/walletManagement/relayTransfer](https://sol.gtokentool.com/en/walletManagement/relayTransfer)

The paying wallet can be a **wallet** or a **private key**. Connect or import it, then click **Refresh**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Payment source"><figcaption><p>Payment wallet: Wallet or Private Key, with the transfer route on the right</p></figcaption></figure>

### 2. Enter the amount, the number of hops, and the final recipient

* **Amount**: 0.1 SOL by default.
* **Final recipient wallet**: the end address.
* **Hops**: quick options of 10 / 50 / 100 / 200 / 500, or a custom number (this is how many relay addresses you get).

Below that, the page shows the estimated gas loss, the estimated service fee, and the estimated arriving amount. Make sure what arrives is enough; too small an amount can fail.

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Transfer parameters"><figcaption><p>Transfer amount, destination wallet, and transfer count</p></figcaption></figure>

### 3. Set the Jito tip and transaction rollback (optional)

The tip can be the default 0.0001, fast 0.0003, faster 0.0008, or custom. **Transaction rollback** is off by default; with it on, failed transactions cost no gas, but you pay a higher Jito bundle tip (the page notes around 0.0008 SOL or more in practice), so it's usually best left off.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Advanced settings"><figcaption><p>Transaction rollback and the bribe tip presets</p></figcaption></figure>

### 4. Generate the relay wallets and save the mnemonic

Click **Generate relay wallet**. The tool builds the relay path **locally**.

{% hint style="danger" %}
Download or write down the relay wallet mnemonic offline as soon as it's generated. The mnemonic is the private key. If you carry on without saving it and something interrupts the run, funds can be stranded at a relay address and are hard to recover. **Already have a mnemonic? Restore task** picks the run back up.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Generate relay wallets"><figcaption><p>Generate relay wallets, with Restore the task below it</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Restore an interrupted task"><figcaption><p>Restore interrupted task: paste 12 or 24 words, then Read task</p></figcaption></figure>

### 5. Check the path and start the transfer

The path reads: start → N relay addresses → destination. Once you've confirmed the mnemonic is saved and the recipient is right, start the transfer and sign in your wallet. The fee line reads **0.0001 SOL per address**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Transfer route and cost estimate"><figcaption><p>Transfer route and cost estimate, with the fee line below</p></figcaption></figure>

{% hint style="info" %}
This tool runs locally. Keep the relay mnemonic offline; the platform won't hold it for you.
{% endhint %}

## Results and notes

* The destination receives close to the estimated amount and the path is traceable on [Solscan](https://solscan.io), which means the transfer is done.
* Actual network fees may vary slightly.
* If you lose the relay mnemonic and the run is interrupted, you may not be able to continue or recover the stranded funds.

## FAQ

### Q: How is this different from a normal transfer

**A:** A normal transfer goes straight from A to B; a relay transfer passes through several locally generated relay addresses before it reaches the destination.

### Q: Do I need to fund each relay address with SOL first

**A:** No. The tool moves the funds along the path itself. Just make sure the paying wallet covers the principal and every fee.

### Q: What if it fails partway

**A:** If you saved the mnemonic, use **Already have a mnemonic? Restore task** to continue. Without it, the risk is high.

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
