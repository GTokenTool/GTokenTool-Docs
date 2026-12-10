# Create a token on SVMBNB

[_<mark style="color:orange;">GTokenTool SVMBNB toolkit</mark>_](https://sol.gtokentool.com)

The S chain has been running hot, and plenty of people want to issue their own token on Solana, but that normally means getting your head around contract code, which is a high bar. [GTokenTool](https://www.gtokentool.com) turns it into a visual page, so you can create and manage tokens on Solana without the overhead. This guide walks through creating your own SOL token on GTokenTool in about a minute.

## Video demo

{% embed url="https://youtu.be/10d8ZWXfUro" %}

## Before you start

1. Install the Phantom wallet extension. Setup guide: [Phantom wallet setup](../../solana/auxiliary-tutorial/phantom-wallet-installation.md)
2. At least 0.13 SOL in the wallet
3. A VPN or accelerator ready, so the connection stays stable
4. The token logo and its details
5. On mobile, use Phantom or the OKX Web3 wallet to create a Solana token. Don't use TokenPocket: it can't upload a logo

## Steps

### 1. Connect Phantom

Open the Solana token page at [https://sol.gtokentool.com](https://sol.gtokentool.com), click connect wallet, and pick your node.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-41-37 (1).png" alt=""><figcaption></figcaption></figure>

**Connect wallet** opens the wallet picker. Choose Phantom, and keep at least 0.03 SOL in it to cover the payment.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-45-31 (1).png" alt=""><figcaption></figcaption></figure>

Once connected, your address shows in the top right.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-46-59 (1).png" alt=""><figcaption></figcaption></figure>

### 2. Enter the token details and upload the logo

With the wallet connected, pick the token mode first, then fill in the details:

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-50-37 (1).png" alt=""><figcaption></figcaption></figure>

**Token name:** the name of the token (for example GT). English, Chinese, or a mix of both is accepted, up to 32 characters.

**Token symbol:** the short ticker (for example G). English, Chinese, or a mix of both is accepted, up to 10 characters.

**Decimals:** decimals define how small a unit the token can be split into. SPL tokens go up to 9 decimals; 6 is common for utility tokens and 9 for high-precision apps, and 0 is usually for NFTs. The values below are a good reference:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption></figcaption></figure>

**Total supply:** with 9 decimals the supply cannot exceed 10 billion; with 8 decimals it cannot exceed 100 billion, and so on.

**Logo:** the token avatar for a Solana token. It is what shows in wallets alongside the token (images up to 2M).

### 3. Add the optional details

If you want to add contact links, click the optional details button to expand that section.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-52-19 (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-52-51 (1).png" alt=""><figcaption></figcaption></figure>

**Website:** the link to your website.

**Telegram:** the link to your Telegram.

**Twitter:** the link to your Twitter.

**Discord:** the link to your Discord.

**Description:** a short description of your token.

**Tags:** up to 5 tags. Type one and click **Add**; remove any tag you no longer want.

### 4. Set a vanity address (optional)

If you want a custom contract, create a token with a vanity address.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-05-37.png" alt=""><figcaption></figcaption></figure>

### 5. Set the authorities (optional)

Metadata update, freeze, and mint authorities.

* **Metadata update authority:** revoking it means you can no longer change the token metadata.
* **Freeze authority:** revoking it means you can no longer freeze tokens in holder wallets.
* **Mint authority:** revoking it makes investors feel safer and is often part of a token succeeding. Once revoked, you can no longer mint more supply.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-08-20.png" alt=""><figcaption></figcaption></figure>

### 6. Use Jito (optional)

When the network nodes are congested, Jito can substantially raise the odds of the token creation landing.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-10-02.png" alt=""><figcaption></figcaption></figure>

### 7. Click Confirm to create the token

Once the details look right, click **Confirm to create**. A wallet prompt appears; click **Confirm** to pay the fee and the token is created.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-11-24.png" alt="" width="389"><figcaption></figcaption></figure>

### 8. Check the token details

A popup confirms the token was created and shows your token address.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-13-20.png" alt=""><figcaption></figcaption></figure>

Click confirm and you land on the token management list, where you can take the token further.

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-14-57.png" alt=""><figcaption></figcaption></figure>

Or open a Solana explorer ([https://solscan.io](https://solscan.io)) to look up the token.

<figure><img src="../../.gitbook/assets/image (253).png" alt=""><figcaption></figcaption></figure>

That is the basic Solana token creation flow done. From there you can create a pool to suit your needs, and the token is ready to trade.

* Raydium pool guide: [Raydium V2: add and remove liquidity](../../solana/auxiliary-tutorial/raydium-v2-add-liquidity-remove-liquidity.md)
* Orca pool guide: [Orca: add and remove liquidity](../../solana/auxiliary-tutorial/ocra-add-liquidity-remove-liquidity.md)
* Meteora pool guide: [Meteora Swap: add and remove liquidity](../../solana/auxiliary-tutorial/meteora-swap-add-liquidity-remove-liquidity.md)

Recommended products:

[<mark style="color:orange;">**Create an OpenBook market ID**</mark>](https://sol.gtokentool.com/#/liquidityManagement)  [<mark style="color:orange;">**Create a liquidity pool**</mark>](https://sol.gtokentool.com/#/liquidityManagement/CreatePool)  [<mark style="color:orange;">**Batch transfer**</mark>](https://sol.gtokentool.com/#/batchTool/batchTransfer/SOL)

## FAQ

### Q: Do I need to open-source a contract to create a Solana token?

**A:** No. A token on Solana is an account created by an official program that is already deployed, and every SPL token uses that same program.

### Q: Why does my wallet show an unknown token or no logo after creating?

**A:** Phantom sometimes lags behind, and the logo, name, and other details can take a while to appear. You can look the token up on a Solana explorer in the meantime.

### Q: When should I revoke authorities?

**A:** A token you plan to add to Raydium needs the freeze and mint authorities revoked. Revoking the metadata update authority is up to you, but once it is gone you can no longer change the metadata.

### Q: Does uploading a logo cost anything?

**A:** No. The platform stores logos on IPFS and uploads are free.

### Q: My token logo disappeared. Is something wrong with the token?

**A:** For a logo to show, the token has to be listed on CoinGecko or Birdeye. Phantom prioritizes efficiency and resource management, so not every token displays its logo, especially new tokens or ones with low TVL or market cap.

### Q: What is a token symbol?

**A:** The short identifier for a token, usually a few upper-case letters, for example SOL or USDC.

### Q: What are decimals, and what should I enter?

**A:** Decimals define how small a unit the token can be split into. SPL tokens go up to 9 decimals; 6 is common for utility tokens, 9 for high-precision apps, and 0 is usually for NFTs.

### Q: Why revoke the metadata update authority?

**A:** Revoking it means the core attributes of the token (name, symbol, image) can no longer change once set. Projects usually do it to show transparency and commitment to the token and its future plans.

### Q: What does revoking the freeze authority mean?

**A:** It shows the creator cannot freeze or unfreeze tokens at will, which strengthens the decentralized character of the token and holder trust in it.

### Q: What does revoking the mint authority mean?

**A:** Once the token is issued, no new tokens can be minted. Projects use it to cap supply, prevent inflation, and protect the scarcity and value of the token.

### Q: How do I keep the token I created safe?

**A:** GTokenTool's creation tool follows standard Solana security practice. Keeping your private key safe and never sharing it with untrusted third parties is the key to protecting your token.

### Q: How long does it take to create a token on GTokenTool?

**A:** The creation itself is quick, usually a few minutes. Once you submit all the required details and pay the fee, the token is live on Solana almost immediately.

### Q: Can I mint more of a Solana SPL token?

**A:** Yes, as long as you kept the mint authority when you created it. If you revoked it, you cannot mint more later.

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the Gitbook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
