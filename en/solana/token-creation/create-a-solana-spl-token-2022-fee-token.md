---
description: Create a Token-2022 token that charges a fee on transfers, with a custom rate, fee cap, and withdrawal address.
---

# Create a Solana SPL Token-2022 fee token

**[Open the tool](https://sol.gtokentool.com/en/Token/createToken)** <!-- tool-cta -->

Token-2022 is Solana's newer token standard. Unlike a standard SPL token, it can charge a transfer fee at the contract level: every transfer deducts a fee at the rate you set, and a withdrawal address collects those fees later for dividends, buybacks, marketing, and other uses. GTokenTool puts all of this into a form, so there's no code to write.

If you only need a plain token without fees, see [Create a Solana token](create-a-solana-token-vanity-address-supported.md). To collect the fees, see [Withdraw SPL Token-2022 fees](how-to-withdraw-spl-token-2022-transfer-fees.md).

## Video tutorial

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## Before you start

1. A computer or phone.
2. A Solana wallet ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
3. The platform service fee is 0.05 SOL. Add account rent, network fees, and other extras and the wallet needs more than 0.05 SOL, in practice around 0.07 SOL. The page shows the exact amount before you submit.
4. A VPN or proxy if the site is blocked where you are, so the connection stays stable.

## Steps

### 1. Connect Phantom

Open the token creation page: [https://sol.gtokentool.com/en/Token/createToken](https://sol.gtokentool.com/en/Token/createToken)

Click **Connect wallet**, approve the connection in your wallet, and select **Main** as the network. The screenshot uses testnet; use Main for a real token.

<figure><img src="../../.gitbook/assets/en-soltokb-create-picker.png" alt=""><figcaption><p>Phantom detected in the connect modal, with Solana Mainnet selected</p></figcaption></figure>

### 2. Choose the token mode, enter the token details, and set the transfer fee

Start with Token mode and choose **Fee token**, then fill in the basics:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-details.png" alt=""><figcaption><p>Transfer Fee Token selected, with the name, symbol, decimals, supply and logo filled in</p></figcaption></figure>

**Token name**: the name of the token (for example GTOKENTOOL). English, Chinese, or a mix of both, up to 32 characters.

**Token symbol**: the ticker (for example GTOKEN). English, Chinese, or a mix of both, up to 10 characters.

**Decimals**: the number of decimal places, 9 by default. Decimals also set the cap on total supply.

**Total supply**: how many tokens are issued. 10 billion at 9 decimals, 100 billion at 8, and so on.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Parameter reference</p></figcaption></figure>

**Description (optional)**: a short description of the token.

**Logo**: the token image, shown in wallets and elsewhere. Up to 2M.

Then set up the fee:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-rate.png" alt=""><figcaption><p>Transfer fee rate, the per-transfer fee cap and the fee payout addresses</p></figcaption></figure>

**Transfer fee rate**: the percentage taken from every transaction or transfer.

**Maximum fee**: the cap on the fee for a single transfer or transaction. Leave it blank to default to the total supply.

**Owner address**: the address that controls every authority over the token. Defaults to the connected wallet.

**Withdrawal wallet address**: the address allowed to withdraw the fees the token collects. Defaults to the connected wallet.

### 3. Add contact links (optional)

To show the project's social links, switch on **Add contact info** and fill in the ones you need.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Add Social Links filled with the website, Telegram, Twitter and Discord</p></figcaption></figure>

**Website**: the project website.

**Telegram**: the Telegram link.

**Twitter**: the Twitter (X) link.

**Discord**: the Discord link.

### 4. Advanced settings (optional)

{% hint style="warning" %}
If you don't understand the advanced features below, leave them untouched and keep the defaults.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltokb-fee-advanced.png" alt=""><figcaption><p>Advanced Settings holds Permanent Delegate, Interest Bearing and Non-transferable</p></figcaption></figure>

**Authority delegation**: delegate the token authority to another address, which can then burn or transfer any amount of the token.

**Interest rate % (0.00 - 100)**: set an interest rate for the token so it works like a bond or other real-world asset and pays interest while held. A transfer fee rate must be set first.

**Non-transferable (soulbound token)**: off by default. When on, the token can't be transferred to other addresses, which suits achievement-style projects.

### 5. Advanced options: vanity contract and authority settings (optional)

**Vanity contract**: to customize the look of the token address, generate a vanity address and then create the token with it.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Generate finds a contract address that starts with the prefix</p></figcaption></figure>

**Authority settings**: decide which authorities to revoke at creation:

* **Revoke update authority**: metadata (name, symbol, logo, and so on) can no longer be changed.
* **Revoke freeze authority**: you can no longer freeze tokens in holder wallets.
* **Revoke mint authority**: no new tokens can be minted, so the total supply is fixed. Revoking mint authority usually reassures buyers.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Advanced Options holds Revoke Update, Revoke Freeze, Revoke Mint and Mint to a specific address</p></figcaption></figure>

### 6. Click "Confirm" to create the token

Check all the details, then click **Confirm**. Your wallet asks you to approve the transaction. Approve it and pay the fee to finish.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Wallet confirmation</p></figcaption></figure>

### 7. Check the token

When creation succeeds, a popup shows the token address and the transaction hash. Copy and save both.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Contract address and transaction hash</p></figcaption></figure>

You can also search the address on the Solana explorer [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Token details on the explorer</p></figcaption></figure>

## Results and notes

* The token is created once the popup shows its address and Solscan finds it.
* The fees from transfers don't arrive automatically. The withdrawal wallet has to collect them; see [Withdraw SPL Token-2022 fees](how-to-withdraw-spl-token-2022-transfer-fees.md).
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
