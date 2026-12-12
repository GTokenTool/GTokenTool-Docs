---
description: Change a token's name, symbol, logo, description, and social links, as long as you still hold the update authority.
---

# Update a Solana token's metadata

**[Open the tool](https://sol.gtokentool.com/en/Token/management/actions/update)** <!-- tool-cta -->

This tutorial shows how to change the on-chain display information (metadata) of a token you've issued: name, symbol, logo, description, website, and social links. Common reasons are a rebrand, a new logo, or fixing something entered wrong at creation.

Whether you can change it depends on the update authority: only tokens created without revoking the update authority, and where the connected wallet holds that authority, can be updated. Once the authority is revoked, the info is locked.

## Video tutorial

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Before you start

1. A Solana wallet that holds the update authority for the token.
2. Enough SOL in the wallet to cover the fee: updating token info costs 0.05 SOL.
3. The token address, plus the new name, symbol, logo, and other details.

## Steps

### 1. Open the token update page and connect a wallet

Open the token update page: [https://sol.gtokentool.com/en/Token/management/actions/update](https://sol.gtokentool.com/en/Token/management/actions/update)

Connect your wallet and select **Main** as the network.

<figure><img src="../../.gitbook/assets/en-soltokb-update-connect.png" alt=""><figcaption><p>Token Update with Solana Mainnet selected and the wallet connected</p></figcaption></figure>

### 2. Enter the token and check the update authority

Enter the token address and the page loads the token's current details.

<figure><img src="../../.gitbook/assets/en-soltokb-update-loaded.png" alt=""><figcaption><p>Token loaded with the name, symbol and description filled in</p></figcaption></figure>

If the connected wallet doesn't hold the update authority, the page shows at the bottom that changes aren't possible. Switch to a wallet that holds it. If the update authority was revoked, the token's info can't be changed at all.

<figure><img src="../../.gitbook/assets/en-soltokb-update-noperm.png" alt=""><figcaption><p>Save metadata changes reports no update permission</p></figcaption></figure>

### 3. Fill in the new token details

Once you've confirmed you hold the update authority, fill in whatever needs updating:

**Token name**: the name of the token (for example GTEST). English, Chinese, or a mix of both, up to 32 characters.

**Token symbol**: the ticker (for example GTT). English, Chinese, or a mix of both, up to 10 characters.

**Logo**: the token image, shown in wallets and elsewhere. Up to 2M.

These fields are optional:

**Description (optional)**: a short description of the token.

**Website**: the project website.

**Telegram**: the Telegram link.

**Twitter**: the Twitter (X) link.

**Discord**: the Discord link.

### 4. Click "Confirm" to submit the change

Check the details and click **Confirm**. When your wallet asks you to approve the transaction, click **Confirm** there too.

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Wallet confirmation</p></figcaption></figure>

{% hint style="warning" %}
In general, if the fee goes through, the change went through. If the fee was charged but the page reports a failure, don't click again. Search the contract address in a Solana explorer and check whether the info has changed.
{% endhint %}

### 5. Check whether the change went through

You can check the token details in your wallet, or search the token address on the [Solana explorer](https://solscan.io/).

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>On-chain info comparison</p></figcaption></figure>

## Results and notes

* The change went through when the Solana explorer shows the new info. On-chain data updates immediately; wallet displays wait for the wallet to fetch the data again.
* As long as the update authority isn't revoked, you can change the info as often as you like. Even so, be careful with a live project.

## FAQ

### Q: Which token info can I update through GTokenTool?

**A:** Metadata such as the token name, symbol, logo, description, and related links.

### Q: What fee does updating token info cost?

**A:** Updating token info costs 0.05 SOL.

### Q: Does the update take effect immediately?

**A:** Yes. On-chain data updates instantly. The data inside your wallet changes once the wallet fetches it again.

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
