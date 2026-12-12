---
description: Sell the tokens you select in a wallet for SOL in one pass; the service fee is 1% of the SOL each trade receives.
---

# Solana sell all tokens

**[Open the tool](https://sol.gtokentool.com/en/walletManagement/swapWalletAllToken)** <!-- tool-cta -->

GTokenTool's **sell all tokens** tool scans a wallet's holdings and sells the ones you tick for SOL. It works from a **wallet** (the connected one) or from a **private key**, and **Auto-select ≥ $** ticks tokens by dollar value in bulk.

Service fee: **1%** of the SOL each trade receives, taken with the swap; **failed swaps are free**. Native SOL stays in your wallet; SPL and Token-2022 are supported. Selling everything **doesn't** close empty token accounts (each holds about 0.00204 SOL of rent, so use [reclaim rent](solana-reclaim-rent.md) separately).

## Before you start

1. A Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), or the private key of the wallet to sell from.
2. Enough SOL in the wallet for the network fee and the service fee.
3. Liquidity in the tokens you plan to sell; with none, the swap fails.
4. Set the network to **Mainnet**. The screenshots here may show "Connect" without a real connection; connect and pick mainnet when you run it.

## Steps

### 1. Open sell all tokens and choose a source

Open [https://sol.gtokentool.com/en/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/en/walletManagement/swapWalletAllToken)

The default **Wallet** mode: connect your wallet, then click **Refresh list**.

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Sell all tokens in wallet mode"><figcaption><p>Source wallets on the Wallet tab, with the connected wallet</p></figcaption></figure>

If you use **Private key** mode, import the key as prompted (don't do it on a device you don't trust).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Sell all tokens in private key mode"><figcaption><p>Source wallets on the Private Key tab, waiting for the key</p></figcaption></figure>

### 2. Select the tokens to sell

The list shows each token's ticker, address, value, and balance. Tick them by hand, or set **Auto-select ≥ $** and click **Select** (the demo value is usually 1; change it to suit). The page totals the selected tokens, their value, and the wallet's total value.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Token list and auto-select"><figcaption><p>Token List: Refresh List, Auto-select ≥ $ and Select, above the token table</p></figcaption></figure>

{% hint style="warning" %}
Selling here is final, and slippage or a failed fill is possible. Check the list before you submit; for large amounts, run a small trade first.
{% endhint %}

### 3. Confirm and sign

Check the fee line (**Fee: 1%**) and submit, then approve in your wallet. A failed swap costs no service fee, though the network fee may still apply.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Confirmation and fee line"><figcaption><p>Totals, the Swap button, and the Fee: 1% line</p></figcaption></figure>

## Results and notes

* The page reports success and your SOL balance rises; verify on [Solscan](https://solscan.io).
* The service fee is 1% of the SOL received from the trades.
* Empty accounts aren't closed automatically; use reclaim rent when you need that.

## FAQ

### Q: Will it force-sell every token

**A:** No. Nothing sells until you select it, and you can select in bulk with the value threshold.

### Q: Why keep some SOL in the wallet

**A:** For the network fee and the 1% service fee. Too low a balance can block the submission.

### Q: What if the list is empty

**A:** Click **Refresh list**. If it's still empty, you may hold nothing, the node may be lagging, or the token can't be traded right now.

### Q: Does a failed trade cost the service fee

**A:** A failed swap costs no service fee; on-chain gas may still apply.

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
