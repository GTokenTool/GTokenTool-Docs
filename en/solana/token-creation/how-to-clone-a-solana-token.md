---
description: Paste an existing token's contract address, let the tool read its details, then edit them and create a new independent token in one go.
---

# How to clone a Solana token

**[Open the tool](https://sol.gtokentool.com/en/Token/cloneToken)** <!-- tool-cta -->

GTokenTool's token clone tool reads the parameters of an existing Solana token (name, ticker, decimals, total supply, description, Logo and so on) and fills them into the creation form. Edit whatever you need, then create the new token, with no code and no re-entering every field by hand, which is where typos creep in.

The clone is a brand-new, independent token with a different contract address; the two have no on-chain link. It suits projects and developers who need to ship a similar token quickly, or who want a prototype or test token.

## Video tutorial

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Before you start

1. A computer or phone.
2. A Solana wallet ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
3. The platform service fee is 0.05 SOL. Add account rent, network fees and other small costs and the wallet needs more than 0.05 SOL on hand, roughly 0.15 SOL; the page shows the exact figure before you submit.
4. The contract address of the token to clone (a valid Solana token address).
5. A stable connection. If the operation fails, switch to a more stable network or turn on full-tunnel VPN mode.

## Steps

### 1. Connect your wallet

Open the token clone page: [https://sol.gtokentool.com/en/Token/cloneToken](https://sol.gtokentool.com/en/Token/cloneToken)

You can switch language in the top right corner. Select the **Main** network node, then click to connect a wallet and confirm in your wallet. The screenshot below uses testnet; select Main for real use.

<figure><img src="../../.gitbook/assets/en-soltokb-clone-connect.png" alt=""><figcaption><p>Connected wallet with Solana Mainnet selected</p></figcaption></figure>

### 2. Enter the contract address of the token to clone

Paste the contract address of the token to clone into the input box.

<figure><img src="../../.gitbook/assets/en-soltokb-clone-address.png" alt=""><figcaption><p>Paste the token address and click Preview</p></figcaption></figure>

If you don't know the address yet, look it up on a third-party price platform or a block explorer. Here's where the contract address sits on a few common platforms:

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>The AVE page</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>The Dexscreener page</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>The GMGN page</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>The PUMP page</p></figcaption></figure>

### 3. Check the token details that were read

After you enter the address, the tool reads the original token's details and fills them into the form: full name, ticker, decimals, total supply, description and Logo. Check the result first to make sure it's the token you want to clone.

<figure><img src="../../.gitbook/assets/en-soltokb-clone-loaded.png" alt=""><figcaption><p>Source token detected and the form prefilled</p></figcaption></figure>

### 4. Edit the clone and configure authorities

Change whatever you need, for example the full name or a new Logo (1000×1000 px recommended; png, jpg or gif; switch networks if the upload fails). Leave anything you don't need to change as it is.

Then decide in the authority settings whether to revoke the update, freeze and mint authorities. Each authority means the same as in a normal token launch; see "Advanced options" in the [Solana token creation tutorial](create-a-solana-token-vanity-address-supported.md).

<figure><img src="../../.gitbook/assets/en-soltokb-clone-edit.png" alt=""><figcaption><p>Edit the copied details and set the authorities</p></figcaption></figure>

### 5. Submit and finish the clone

When everything looks right, submit. Your wallet opens a transaction prompt; click `Confirm`. The page then pops up the new token's address.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Confirm in your wallet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>The new token's contract address</p></figcaption></figure>

## Results and notes

* A popup with the new token address, plus the token showing up on the **Manage tokens** page, means the clone is done.
* The clone's contract address differs from the original; it's a fully independent token.
* Revoked authorities can't be restored, so check the authority settings before you submit.

## FAQ

### Q: Will the clone have the same contract address (CA)?

**A:** No. On Solana, each token's contract address (mint address) is derived from a unique keypair. Even with identical metadata, a cloned token gets a brand-new address and stands as an independent project, with no on-chain asset link to the original.

### Q: What does cloning a token cost?

**A:** The same as creating a token: a 0.05 SOL platform service fee. You also pay a small Solana network fee and account rent, so the wallet needs more than 0.05 SOL; the page shows the exact figure before you submit.

### Q: Can I clone a Token-2022 token?

**A:** Yes. The clone tool mainly copies SPL token metadata, and Token-2022 tokens are supported the same way.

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
