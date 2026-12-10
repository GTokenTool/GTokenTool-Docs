---
description: "Lock liquidity on Sui: send LP tokens to the burn address to lock them permanently."
---

# Lock liquidity on Sui

Locking liquidity means sending a pool's LP tokens to the burn address, where no one can retrieve them later. That proves to your community that the liquidity cannot be pulled. This guide uses a plain transfer from the wallet; before you start, check that the network is correct and the wallet holds enough SUI for gas.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush) and back it up: [Sui Wallet setup and usage](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. LP tokens to lock in the wallet (the tokens you received after adding liquidity).
3. Enough SUI in the wallet to pay gas.
4. The burn address: `0x0000000000000000000000000000000000000000000000000000000000000000`

## Steps

### 1. Open the wallet and start a send

Open the wallet, click `send`, and find the LP tokens you received after adding liquidity.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Choose the LP tokens to send

Select the LP tokens you want to lock and click `Next Step`.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Enter the burn address

Enter the burn address (see Before you start) as the recipient and click `Next Step`.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Choose the amount and confirm

Enter the amount to send (this is the share of liquidity you are locking), click `confirm`, and approve the transaction in your wallet.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**This cannot be undone.** LP tokens sent to the burn address can never be retrieved.
{% endhint %}

## Results and notes

* Once the transaction confirms, the LP tokens are in the burn address and the liquidity is locked for good.
* Locking **cannot be reversed**, so check the token and the amount before you sign.
* The burn address is all zeros and no private key controls it; double-check the address.
* Locking only changes who owns the LP tokens. It does not affect trading in the pool.

## FAQ

### Q: Can I unlock it afterwards?

**A:** No. The burn address has no matching private key, so tokens sent there can never be retrieved.

### Q: How do I control how much gets locked?

**A:** By the amount you send. Send all your LP tokens to lock 100%; send part of them to lock that share.

### Q: Can the pool still be traded after locking?

**A:** Yes. Locking only prevents the LP tokens from being redeemed; swaps in the pool work as usual.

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
