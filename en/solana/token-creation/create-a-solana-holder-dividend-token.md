---
description: "Create a holder dividend token on Token-2022: charge a transfer fee at a rate you set and share it out to holders."
hidden: true
---

# Create a Solana holder dividend token

**[Open the tool](https://sol.gtokentool.com/en/Token/createToken)** <!-- tool-cta -->

A holder dividend token is built on the Token-2022 standard. You set a transfer fee rate at creation, and every transfer from then on is charged that fee, which the system shares out to holders in proportion to their balance. Trading pays dividends. The whole setup runs through the interface, with no smart contract to write.

If you just want to collect the fees yourself, see [Create a Solana SPL Token-2022 fee token](create-a-solana-spl-token-2022-fee-token.md).

## Video tutorial

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

## Before you start

1. A computer or phone.
2. A Solana wallet such as Phantom ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
3. The platform service fee is 0.05 SOL. Add account rent, network fees, and other extras and the wallet needs more than 0.05 SOL. The page shows the exact amount before you submit.
4. A VPN or proxy if the site is blocked where you are, so the connection to Solana mainnet stays stable.

## Steps

### 1. Connect Phantom

Open the token creation page: [https://sol.gtokentool.com/en/Token/createToken](https://sol.gtokentool.com/en/Token/createToken)

Click **Connect wallet**, approve the connection in your wallet, and select **Main** as the network. The screenshot uses testnet; use Main for a real token.

<figure><img src="../../.gitbook/assets/en-soltok-div-connect-modal.png" alt=""><figcaption><p>Connect a wallet on Solana to continue, with Phantom detected</p></figcaption></figure>

### 2. Choose the token mode, enter the token details, and set the transfer fee

Start with Token mode and choose **Holder dividend**, then fill in the basics:

{% hint style="warning" %}
After you choose Holder dividend, the page warns you that this token only works on Raydium V3 and no other DApp supports it, so use it with care.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltok-div-basic-info.png" alt=""><figcaption><p>Basic Info filled in: name, symbol, decimals, supply and description</p></figcaption></figure>

**Token name**: the name of the token (for example GTOKEN). English, Chinese, or a mix of both, up to 32 characters.

**Token symbol**: the ticker (for example G). English, Chinese, or a mix of both, up to 10 characters.

**Decimals**: the number of decimal places, 9 by default. Decimals also set the cap on total supply.

**Total supply**: how many tokens are issued. 10 billion at 9 decimals, 100 billion at 8, and so on.

**Description (optional)**: a short description of the token.

**Logo**: the token image, shown in wallets and elsewhere. Up to 2M.

Then set up the fee:

<figure><img src="../../.gitbook/assets/en-soltok-div-transfer-fee.png" alt=""><figcaption><p>Transfer Fee % set to 5 with a per-transfer fee cap of 1000</p></figcaption></figure>

**Transfer fee rate**: the percentage taken from every transaction or transfer.

**Maximum fee**: the cap on the fee for a single transfer or transaction.

**Authority wallet address**: the address that controls every authority over the token. Defaults to the connected wallet.

### 3. Add contact links (optional)

To show the project's social links, switch on **Add contact info** and fill in the ones you need.

<figure><img src="../../.gitbook/assets/en-soltok-div-social-links.png" alt=""><figcaption><p>Add Social Links turned on with Website, Telegram, Twitter and Discord</p></figcaption></figure>

**Website**: the project website.

**Telegram**: the Telegram link.

**Twitter**: the Twitter (X) link.

**Discord**: the Discord link.

### 4. Advanced settings (optional)

{% hint style="warning" %}
If you don't understand the advanced features below, leave them untouched and keep the defaults.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltok-div-advanced.png" alt=""><figcaption><p>Advanced Settings: Permanent delegate, Interest bearing % and Non-transferable</p></figcaption></figure>

**Authority delegation**: delegate the token authority to another address, which can then burn or transfer any amount of the token.

**Interest rate % (0.00 - 100)**: set an interest rate for the token so it works like a bond or other real-world asset and pays interest while held. A transfer fee rate must be set first.

**Non-transferable (soulbound token)**: off by default. When on, the token can't be transferred to other addresses, which suits achievement-style projects.

### 5. Advanced options: vanity contract and authority settings (optional)

**Vanity contract**: to customize the look of the token address, generate a vanity address and then create the token with it.

<figure><img src="../../.gitbook/assets/en-soltok-div-vanity.png" alt=""><figcaption><p>Set vanity + opens the Prefix and Suffix generator</p></figcaption></figure>

**Authority settings**: decide which authorities to revoke at creation:

* **Revoke update authority**: metadata (name, symbol, logo, and so on) can no longer be changed.
* **Revoke freeze authority**: you can no longer freeze tokens in holder wallets.
* **Revoke mint authority**: no new tokens can be minted, so the total supply is fixed. Revoking mint authority usually reassures buyers.

<figure><img src="../../.gitbook/assets/en-soltok-div-authority.png" alt=""><figcaption><p>Advanced Options: Revoke Update, Revoke Freeze and Revoke Mint</p></figcaption></figure>

### 6. Click "Confirm" to create the token

Check all the details, then click **Confirm**. Your wallet asks you to approve the transaction. Approve it and pay the fee to finish.

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>Wallet confirmation</p></figcaption></figure>

### 7. Check the token

When creation succeeds, a Withdrawal wallet window pops up first, followed by the token address.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>Withdrawal wallet private key</p></figcaption></figure>

{% hint style="danger" %}
The Withdrawal wallet window shows the private key of the withdrawal wallet, and it appears only once. Copy it and store it safely, never send it to anyone, then click **Confirm** to close the window.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>Token contract address</p></figcaption></figure>

Next, open **Manage tokens**, find the token you just created in the holder dividend list, and manage it from there. You can also paste the token address into the search box at the top of the page.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>Token list</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>Token search result</p></figcaption></figure>

You can also search the token address on the Solana explorer [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>Token details on the explorer</p></figcaption></figure>

## Results and notes

* The token is created once the popup shows its address and you can find it in the holder dividend list under Manage tokens or on Solscan.
* The withdrawal wallet's private key appears only once, so save it before you close the popup.
* Holder dividend tokens only work on Raydium V3; no other DApp supports them.
* Revoked update, freeze, and mint authorities can't be restored, so think it through before you create.
* If anything is unclear, join the official Telegram group: [https://t.me/gtokentool](https://t.me/gtokentool)

## FAQ

### Q: Do I need to open-source a contract to create a token on Solana?

**A:** No. A Solana token is an account created by a contract that Solana has already published, and every SPL token uses the same contract.

### Q: Why does my wallet show an unknown token or no logo after creating?

**A:** Phantom sometimes lags before it shows the logo and token name. Search the token address in a Solana explorer in the meantime.

### Q: Does uploading a logo cost anything?

**A:** No. Logos are stored on IPFS and uploads are free.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
