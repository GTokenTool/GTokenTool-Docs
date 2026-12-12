---
description: Convert between SOL and WSOL at 1:1; the page lists it as free for a limited time, and unwrapping works only for the full amount.
---

# WSOL wrap and unwrap

**[Open the tool](https://sol.gtokentool.com/en/walletManagement/WSOL)** <!-- tool-cta -->

GTokenTool's **WSOL exchange** converts between native SOL and Wrapped SOL (WSOL) at **1 SOL = 1 WSOL**, without an AMM and without slippage. Useful when you need WSOL for DeFi, market making, or batch trading.

The page lists the fee as **free for a limited time** (no service fee). The first time you wrap SOL into WSOL, a WSOL token account is created and about **0.00204 SOL** of rent is locked; unwrapping and closing the account returns it. Because of how the mechanism works, **WSOL to SOL is all or nothing**.

## Before you start

1. A Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. For wrapping, enough SOL for the amount, the rent, and the network fee. For unwrapping, WSOL in the wallet.
3. Set the network to **Mainnet**. The screenshots here may show "Connect" without a real connection; connect and pick mainnet when you run it.

## Steps

### 1. Open WSOL exchange and connect your wallet

Open [https://sol.gtokentool.com/en/walletManagement/WSOL](https://sol.gtokentool.com/en/walletManagement/WSOL)

The default direction is **SOL → WSOL**.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="WSOL wrap form"><figcaption><p>SOL on top, WSOL below, the amount mirrored 1:1</p></figcaption></figure>

### 2. Enter an amount and confirm the wrap

Enter an amount, or use **25% / 50% / 75% / MAX**. Once you've checked the rate is 1:1, click connect/confirm and sign in your wallet.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="Confirm the wrap"><figcaption><p>1 SOL = 1 WSOL, then Confirm and Limited-Time Free</p></figcaption></figure>

### 3. Switch to unwrap (WSOL → SOL)

Click the swap arrow in the middle to switch to WSOL → SOL. The percentage buttons disappear, and the page keeps reminding you that WSOL to SOL only works for the full amount.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="WSOL unwrap direction"><figcaption><p>Switched to WSOL on top, with the full-balance warning</p></figcaption></figure>

{% hint style="warning" %}
Unwrapping is all or nothing. If you only want to move part of your WSOL, handle it in another tool first, or wrap only as much as you need.
{% endhint %}

### 4. Confirm the unwrap

Confirm and sign. When the unwrap succeeds and the WSOL account closes, the rent locked earlier comes back.

## Results and notes

* The SOL and WSOL balances change as expected; verify on [Solscan](https://solscan.io).
* The fee is as listed on the page, free for a limited time; the network fee is still charged on-chain.
* The roughly 0.00204 SOL of rent from the first wrap comes back when the WSOL account closes on a full unwrap.

## FAQ

### Q: Is there any slippage

**A:** No. This is a 1:1 wrap and unwrap that bypasses any AMM.

### Q: Why can't I unwrap just part of it

**A:** The WSOL account mechanism doesn't allow it, so the page requires the full amount.

### Q: Why did my SOL drop a little when wrapping

**A:** Besides the amount you wrapped, creating the WSOL account the first time locks about 0.00204 SOL of rent, plus the network fee.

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
