---
description: Generate Solana vanity addresses with a custom prefix or suffix on your own machine, no service fee.
---

# Solana vanity address

**[Open the tool](https://sol.gtokentool.com/en/walletManagement/LiangHao)** <!-- tool-cta -->

GTokenTool's **vanity address generator** brute-forces Solana addresses carrying the prefix and/or suffix you specify, all locally. You can set case sensitivity and the number of threads. It suits brand receiving addresses and any address you want people to recognize at a glance.

The service fee is **none**. The character set is Base58 (58 characters), which **excludes** `0`, `O`, `I`, and `l`.

## Video tutorial

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Before you start

1. A computer, desktop browser preferred. The more threads you run, the more CPU it uses.
2. Optional: a Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), to import the generated key later.
3. The tool **doesn't require a wallet connection**. Just set the network to **Solana Mainnet**.
4. Keep the prefix and suffix short. Every extra character makes the search exponentially longer.

## Steps

### 1. Open the vanity address page

Open [https://sol.gtokentool.com/en/walletManagement/LiangHao](https://sol.gtokentool.com/en/walletManagement/LiangHao)

Check the top right shows Chinese and **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Vanity address generator page"><figcaption><p>The Solana Vanity Wallet Generator page</p></figcaption></figure>

### 2. Set the prefix, suffix, and options

* **Vanity prefix** / **Vanity suffix**: fill in either one or both. When you set both, an address has to match both.
* **Case sensitive**: off by default. Turn it on when exact capitalization matters.
* **Threads**: 1 / 4 / 8 / 16, with 1 as the default. Raise it to search faster if the machine can handle it.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Prefix and suffix"><figcaption><p>Prefix and Suffix filled in, with the example address</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Turning on case sensitivity"><figcaption><p>Case sensitive switched to Yes</p></figcaption></figure>

{% hint style="warning" %}
Don't use characters Base58 leaves out: `0`, `O`, `I`, `l`. A long custom string can run for a very long time without a hit.
{% endhint %}

### 3. Generate and save the private key

Click **Generate**. The page shows how many it has produced, the speed, the difficulty, and the estimated time. **Save the private key immediately** when it hits, then import it into Phantom or another wallet. Click **Stop** to abort.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Generate and stop"><figcaption><p>The Threads row with the Generate and Stop buttons</p></figcaption></figure>

{% hint style="danger" %}
A private key is control of the assets. Back it up offline and don't screenshot it into a chat app; lose it and it's gone for good. A vanity address stands out, so guard it even more carefully.
{% endhint %}

## Results and notes

* The target address and its private key appear, which means the search succeeded.
* There's no service fee; on-chain actions after importing the wallet still need SOL.
* The underlying security is the same as any other wallet, but a vanity address is a likelier target for phishing and social engineering.

## FAQ

### Q: Is a vanity wallet as safe as a normal one

**A:** The cryptography is identical. A vanity address draws more attention, so guard the private key more strictly.

### Q: Does it cost anything

**A:** GTokenTool charges nothing for local generation. Beware of scam services that promise to produce vanity addresses for you in seconds.

### Q: Can I use any characters I like

**A:** No. They have to be valid Base58, and `0`, `O`, `I`, and `l` aren't allowed.

### Q: Can a lost private key be recovered

**A:** No. No central service holds your key, so losing it is permanent.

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
