---
description: How creating a token on TON works, step by step
---

# Create a token on TON

**[Open the tool](https://ton.gtokentool.com/create)** <!-- tool-cta -->

**The TON token creator** is built for teams and developers who need to issue an asset quickly. There is no code to write, confirmation is fast, and the flow is built to be safe and compliant, so you set your own token parameters and deploy the contract in one go.

On the GTokenTool TON site, fill in the token name, symbol, decimals, initial mint amount, description and logo, then connect a wallet and sign the deploy transaction to issue a Jetton on TON.

## Video tutorial

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Before you start

1. A Tonkeeper wallet ([Install the Tonkeeper wallet](install-the-tonkeeper-wallet.md)).
2. The platform service fee is **5 TON**; on-chain gas is charged on top, at whatever your wallet confirmation screen shows. Keep 5 TON for the fee in the wallet and leave some room for gas.
3. A logo: no larger than 1M, ideally a 256×256 PNG with a transparent background. You can also paste an image URL instead.
4. Token details: full name, symbol, decimals (9 by default), initial mint amount, and an optional description.
5. TON mainnet is the default; for testnet, add `?testnet` to the URL.

## Steps

### 1. Connect a wallet

Open the token creation page at [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create) and click **Connect wallet** in the top right.

In the popup, choose **Wallets**, then **Tonkeeper**, and confirm the connection in your wallet.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Click Connect wallet in the top right to open Connect your TON wallet</p></figcaption></figure>

### 2. Fill in the token details

**Logo:** click **Upload image** and pick a file from your computer (1M max), or paste an image URL into the field. A 256×256 PNG with a transparent background works best.

**Token name:** the token's full name, for example `GToken tutorial sample`. Spaces are allowed, and it is usually 1–3 words.

**Token symbol:** the ticker shown in wallet balances, for example `GTD`. It is usually 3–5 uppercase letters.

**Decimals:** the number of decimal places, 9 by default, which is also the TON default.

**Amount to create:** the initial supply minted and sent to the creating wallet at deployment. Decimals are supported.

**Description:** optional, one sentence about the project.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Create token form with Upload Logo, Token name, Symbol, Decimals, Initial supply and Description filled in</p></figcaption></figure>

### 3. Check the fees and deploy

The **Fee breakdown** at the bottom of the page lists the **5 TON** service fee; on-chain gas is whatever your wallet confirmation screen shows.

When everything looks right, click **Deploy**, confirm the transaction in Tonkeeper and pay the fees, then wait for it to land on-chain. (The wallet popup may be titled Keeper; it is the same wallet. Before you connect, the button reads **Connect wallet**; it only changes to **Deploy** once a wallet is connected.)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>The Connect wallet button above the Fee breakdown, which lists the 5 TON platform fee</p></figcaption></figure>

### 4. After deployment

Once the deploy succeeds, the page jumps to the token detail page, where you can see the contract address, holders and token details.

* To mint more, change the name, symbol or description, or renounce admin rights, use **Manage token**.
* New tokens do not show up in Tonkeeper's asset list automatically; turn them on under **Token settings** in the wallet.

## Results and notes

* The page jumping to the token detail page with the contract address searchable in a TON explorer means the deploy is done.
* The platform service fee is 5 TON, with on-chain gas on top; the exact amount is whatever your wallet confirmation screen shows.
* The creating wallet is the token admin: it can change the name, symbol, description and logo, and mint more. Once you are sure no further changes are needed, you can renounce admin rights (2 TON service fee plus gas, and it cannot be undone).

## FAQ

### Q: What does error 503 mean?

**A:** The network connection is unstable. Refresh the page and try again.

### Q: Why can't I see the token in my Tonkeeper wallet?

**A:** First check the wallet address, since TON addresses come in several formats and you need the one you actually created the token with. Then check whether the token is switched on under **Token settings** in the wallet.

### Q: How much TON do I need in the creating wallet?

**A:** The platform service fee is 5 TON, with on-chain gas on top. Keep 5 TON for the fee and leave some room for gas.

### Q: Is there a character limit on the name or symbol?

**A:** Follow the on-page hints: the full name is usually 1–3 words and the symbol usually 3–5 uppercase letters.

### Q: Can I change the token details after deploying?

**A:** Yes. The creating wallet is the token admin, so you can change the name, symbol, description and logo, and mint more, under **Manage token**. Once you are sure no further changes are needed, you can renounce admin rights (2 TON service fee plus gas, and it cannot be undone).

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
