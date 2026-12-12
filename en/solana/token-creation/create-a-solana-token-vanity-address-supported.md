---
description: Create an SPL token on Solana without writing code, with an optional vanity contract address.
---

# Create a Solana token (vanity address supported)

**[Open the tool](https://sol.gtokentool.com/en/Token/createToken)** <!-- tool-cta -->

GTokenTool turns SPL token creation into a form: enter the name, symbol, decimals, and supply, upload a logo, and confirm to issue the token on Solana. No code required. The tool can also generate a vanity contract address, and you choose at creation whether to revoke the update, freeze, and mint authorities.

This guide covers the standard SPL token. If you need a token that charges a fee on transfers, see [Create an SPL Token-2022 fee token](create-a-solana-spl-token-2022-fee-token.md).

## Video tutorial

{% embed url="https://youtu.be/lWb8YsgsTTA?si=t8B6hd5b8YZ32Qix" %}

## Before you start

1. A Solana wallet ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The platform service fee is 0.05 SOL. Add account rent, network fees, and other extras and the wallet needs more than 0.05 SOL, in practice around 0.07 SOL or more. The page shows the exact amount before you submit.
3. A VPN or proxy if the site is blocked where you are, so the connection stays stable.
4. A logo for the token and its details (name, symbol, supply, description, social links).
5. On mobile, use Phantom or OKX Web3 wallet, not TP wallet: TP wallet can't upload a logo.

## Steps

### 1. Connect Phantom

Open the token creation page: [https://sol.gtokentool.com/en/Token/createToken](https://sol.gtokentool.com/en/Token/createToken)

Click **Connect wallet**, approve the connection in your wallet, and select **Main** as the network. Once connected, your wallet address appears in the top right corner. The screenshot uses testnet; use Main for a real token.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Connect a wallet with Solana Mainnet selected</p></figcaption></figure>

### 2. Choose the token mode, enter the token details, and upload a logo

Start with Token mode. This guide creates a standard SPL token, so choose **Standard token**, then fill in the details:

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Name, symbol, decimals, supply and logo filled in</p></figcaption></figure>

**Token name**: the name of the token (for example GTokenTool). English, Chinese, or a mix of both, up to 32 characters.

**Token symbol**: the ticker (for example GTT). English, Chinese, or a mix of both, up to 10 characters.

**Decimals**: how small a unit the token can be split into. SPL tokens max out at 9 decimals. 6 is common for utility tokens, 9 for high-precision apps, and 0 is usually for NFTs. The table below is a good reference:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Decimals reference</p></figcaption></figure>

**Total supply**: how many tokens are issued. The cap depends on decimals: 10 billion at 9 decimals, 100 billion at 8, and so on.

**Description (optional)**: a short description of the token.

**Logo**: the token image, shown in wallets and elsewhere. Up to 2M.

### 3. Add contact links (optional)

To show the project's social links, switch on **Add contact info** and fill in the ones you need. Leave the rest blank.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Add Social Links filled with website, Telegram, Twitter and Discord</p></figcaption></figure>

**Website**: the project website.

**Telegram**: the Telegram link.

**Twitter**: the Twitter (X) link.

**Discord**: the Discord link.

### 4. Advanced options (optional)

**Vanity contract**: to customize the look of the token address, generate a vanity address and then create the token with it.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Set vanity generates a contract address that starts with the prefix</p></figcaption></figure>

**Authority settings**: decide whether to revoke the token's update, freeze, and mint authorities at creation, and whether to mint the supply to another address.

* **Revoke update authority**: metadata (name, symbol, logo, and so on) can no longer be changed.
* **Revoke freeze authority**: you can no longer freeze tokens in holder wallets.
* **Revoke mint authority**: no new tokens can be minted, so the total supply is fixed. Revoking mint authority usually reassures buyers.
* **Mint to a specific address**: the supply is minted to the address you enter instead of the wallet creating the token.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Advanced Options holds Revoke Update, Revoke Freeze and Revoke Mint</p></figcaption></figure>

{% hint style="warning" %}
Revoking an authority can't be undone. If you plan to add liquidity on Raydium later, you need to revoke the freeze and mint authorities. The update authority is your call; once revoked, metadata can't be changed.
{% endhint %}

### 5. Click "Confirm" to create the token

Check all the details, then click **Confirm**. Your wallet asks you to approve the transaction. Approve it and pay the fee to finish.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Confirm sends the creation transaction and shows the 0.05 SOL fee</p></figcaption></figure>

### 6. Check the token details

When creation succeeds, a popup shows the token address. Copy and save it. You can also search the address on the Solana explorer [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Token details on the explorer</p></figcaption></figure>

## Results and notes

* The token is created once the popup shows its address and Solscan finds it. Create a liquidity pool next if you want it tradeable.
* Your wallet may show an unknown token or no logo at first. Wallet data often lags behind; see the FAQ below.
* Revoked update, freeze, and mint authorities can't be restored. If you may need to mint more later, keep the mint authority at creation.

## FAQ

### Q: Do I need to open-source a contract to create a token on Solana?

**A:** No. A Solana token is an account created by a contract that Solana has already published, and every SPL token uses the same contract.

### Q: Why does my wallet show an unknown token or no logo after creating?

**A:** Phantom sometimes lags before it shows the logo and token name. Search the token address in a Solana explorer in the meantime.

### Q: When do I need to revoke authorities?

**A:** Tokens that will add liquidity on Raydium must revoke the freeze and mint authorities. Whether you revoke the metadata update authority is up to you; once revoked, metadata is locked.

### Q: Does uploading a logo cost anything?

**A:** No. Logos are stored on IPFS and uploads are free.

### Q: My token logo disappeared. What happened?

**A:** The token may not meet the wallet's display requirements. For the logo to show, a token usually needs to be listed on CoinGecko or Birdeye.so. To save resources, Phantom doesn't show logos for every token, especially new tokens and tokens with low TVL or market cap.

### Q: What is a token symbol?

**A:** A short identifier for the token, usually a few uppercase letters such as SOL or USDC. It's the token symbol field on the creation page.

### Q: What are decimals, and what should I enter?

**A:** Decimals define the smallest unit the token can be split into. SPL tokens max out at 9 decimals. 6 is common for utility tokens, 9 for high-precision apps, and 0 is usually for NFTs.

### Q: Why revoke the metadata update authority?

**A:** Once revoked, the token's core details (name, symbol, image, and so on) can't be changed. Projects usually do this to show the team won't touch the token info again.

### Q: What does revoking the freeze authority mean?

**A:** After revoking it, the creator can't freeze or unfreeze anyone's tokens, which gives holders more confidence in the token.

### Q: What does revoking the mint authority mean?

**A:** After revoking it, no more tokens can be minted once issuance is complete. The supply is fixed, which prevents inflation.

### Q: How do I keep the token I created safe?

**A:** GTokenTool's token creation tool follows the standard security practices of the Solana network. The key to safety is protecting your private key and never sharing it with an untrusted third party.

### Q: How long does it take to create a token?

**A:** Usually a few minutes. Once you submit all the details and pay the fee, the token is live on Solana almost immediately.

### Q: Can I mint more of a Solana SPL token later?

**A:** Yes, as long as you kept the mint authority at creation. If you revoked it, you can't mint more.

### Q: What if I don't have enough SOL for gas?

**A:** The platform service fee is 0.05 SOL. Account rent and network fees for the token and its accounts add up to roughly 0.13 SOL in total, so keep enough in the wallet. This isn't a fixed total; the page shows the exact amount before you submit.

### Q: Why won't the token transfer?

**A:** The recipient needs an associated Token Account first (create one with `spl-token create-account`).

### Q: I revoked an authority by mistake. Can I undo it?

**A:** No. Revoked authorities can't be restored. If you burn the mint authority by mistake, for example, you can never mint again, so plan ahead.

### Q: I want my icon and details to show on CoinMarketCap and similar sites. What do I need to do?

**A:** Upload the token metadata through Metaplex.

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
