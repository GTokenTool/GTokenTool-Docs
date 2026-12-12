---
description: Scan private keys in your browser to get an ordinary EVM wallet with a memorable ending like 8888.
---

# Vanity wallets

**[Open the tool](https://www.gtokentool.com/en/wallet/vanity?chainId=56)** <!-- tool-cta -->

The vanity wallet tool keeps generating private keys, deriving addresses, and comparing them, and stops as soon as an address matches your prefix or suffix (a trailing 8888 is the most popular). The result is an ordinary EVM wallet with no extra permissions that imports straight into MetaMask.

## Before you start

1. An EVM wallet tools page: [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. A prefix or suffix in mind. Hex only uses `0-9` and `a-f`, for example `8888`, `6666`, `abcd`.
3. More characters means a longer scan: 3 characters take a few seconds, 4 take about half a minute, 5 can take over ten minutes.

## Steps

### 1. Enter a prefix or suffix

Open the page and put the characters you want in **Suffix**. If you want a prefix, fill in **Prefix (optional)** as well. Leave out `0x`.

<figure><img src="../../.gitbook/assets/en-ft-vanity-form.png" alt=""><figcaption><p>Enter a prefix or suffix, then start the scan</p></figcaption></figure>

### 2. Start the scan

Click `Start scan` and your browser generates private keys and compares addresses locally, over and over. Let it run and leave the page open.

### 3. Save the address and private key

The scan stops when an address matches your prefix or suffix, and the page shows the address and private key. Click `Copy private key` or `Download backup` and store it offline right away.

<figure><img src="../../.gitbook/assets/en-ft-vanity-result.png" alt=""><figcaption><p>The address and private key after a match</p></figcaption></figure>

## Results and notes

* A vanity wallet is an ordinary EVM wallet with no extra permissions; the only difference is an address that is easy to remember and recognize.
* Keys are generated locally and never uploaded, but a key kept on this device is a key exposed on this device.
* Never send private keys through a chat app, and clear the browser data if you use a shared computer.
* Vanity addresses usually serve as bot wallets or burner wallets; keep long-term funds in a hardware wallet.

## FAQ

### Q: Is a vanity wallet safe?

**A:** The key is generated on your machine, exactly like any wallet you create yourself. Export it for offline storage and treat it as a hot wallet.

### Q: How long does a 4-character suffix take?

**A:** It depends on the characters, anywhere from a few seconds to tens of minutes. Start it and let it run instead of refreshing over and over.

### Q: Can I use it as my main wallet?

**A:** You can, but vanity addresses usually hold bot balances and small amounts; long-term funds belong in a hardware wallet.

### Q: Can I generate more than one at a time?

**A:** Yes. Use Batch-generate wallets to create a whole batch of addresses and keys in one run.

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
