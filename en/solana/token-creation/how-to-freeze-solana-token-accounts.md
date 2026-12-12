---
description: Use a token's freeze authority to freeze or unfreeze holder accounts, one at a time or in bulk.
---

# How to freeze Solana token accounts

**[Open the tool](https://sol.gtokentool.com/en/Token/management/actions/freeze)** <!-- tool-cta -->

The freeze account tool lets a project that holds freeze authority lock the token accounts of specific users. A frozen account can't receive the token or send it out, which works like an on-chain blocklist. You can unfreeze it whenever you like. Both SPL and Token-2022 tokens are supported.

Common uses: freezing stolen assets during a hack or exploit so they can't be moved further, and stopping malicious users or bots from touching the project's token. The tool handles a single address, or you can filter holder accounts first and act on them in bulk.

## Before you start

1. Freeze authority was kept when the token was created, and the connected wallet is the freeze authority address. If the freeze authority has already been revoked, this feature won't work.
2. The target addresses to freeze (or unfreeze): either holder wallet addresses or token account addresses.
3. Enough SOL in the wallet to cover the fee and the on-chain network fee. **Operation summary** on the right shows what this run costs (in the screenshots, 0.05 SOL for a single freeze and 0.0001 SOL per address for a bulk freeze; defer to what the page actually shows).

## Steps

### 1. Open the freeze account page and connect your wallet

Open the freeze account page: [https://sol.gtokentool.com/en/Token/management/actions/freeze](https://sol.gtokentool.com/en/Token/management/actions/freeze)

Connect your wallet and select **Main** (mainnet) as the network node.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Connect a wallet on Solana to continue, with Phantom detected</p></figcaption></figure>

### 2. Choose single or bulk freeze and unfreeze

Two modes sit at the top of the page: **Freeze / unfreeze** handles one address at a time, and **Bulk freeze / unfreeze** filters holder addresses and processes them together (see step 4).

For a single account, click **Freeze / unfreeze**. Use it to freeze or unfreeze one holder wallet or token account. A frozen account can't receive the token or send it out.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Freeze / Thaw handles one holder wallet or token account</p></figcaption></figure>

### 3. Enter the address, then freeze or unfreeze

Start with **Token address**. Once it loads, **Operation summary** on the right shows the freeze authority address and whether the connected wallet holds it (you can only continue when it reads that the current wallet holds the authority).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Load the token address and read the Freeze Authority check</p></figcaption></figure>

Then work through the **Operation address** fields in order:

1. **Address type**: choose **Holder wallet address** or **Token account address**.
2. **Address**: enter the address to act on.
3. **Action**: choose **Freeze** or **Unfreeze**.

When the fields are filled, the operation summary on the right shows the token ticker, the target address's token balance and its freeze status. Check it, click the button on the right and confirm the transaction in your wallet.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Holder Wallet Address and the Freeze action selected</p></figcaption></figure>

### 4. Bulk freeze and unfreeze

To handle several addresses at once, click **Bulk freeze / unfreeze**. It filters holder addresses first, then freezes or unfreezes every selected account in one go.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Batch Freeze / Thaw filters holders before processing</p></figcaption></figure>

**① Enter the token address**: same as a single operation, start with the token address.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Load the token address first in batch mode</p></figcaption></figure>

**② Pick the address type and action**: the address type is **Holder wallet address** or **Holder account address**; the action is **Freeze** or **Unfreeze**.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Address Type and the Freeze action in Filter holders</p></figcaption></figure>

**③ Set filters (optional)**: fill in **Holdings value** (≥ how many SOL) and **Token balance** (≥ how much). Holdings value is converted into a token amount at the current price; if you fill both, any address meeting either condition is kept.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Holdings Value and Token Balance are optional filters</p></figcaption></figure>

**④ Add an allowlist (optional)**: one wallet address per line. Addresses on the allowlist are never frozen.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>WhiteList addresses are never frozen</p></figcaption></figure>

**⑤ Generate the freeze list**: click **Query holder wallet addresses** and the matching addresses go into the **blocklist**, with a count. Review the list entry by entry, submit the bulk operation and confirm the transaction in your wallet.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>The BlackList lists the addresses to freeze, with a count</p></figcaption></figure>

## Results and notes

* When the operation finishes, enter that address again in the single mode and check **Freeze status** on the right to confirm the result.
* Freezing affects only the frozen accounts, not the token's overall circulation.
* Review the blocklist and allowlist carefully before a bulk freeze so you don't freeze legitimate users by mistake. An account frozen in error can be restored with **Unfreeze**.

## FAQ

### Q: What does freezing (blocklisting) an account do?

**A:** Freezing an account temporarily blocks it from sending or receiving that token. Until it's unfrozen, the account can't receive the token, send it out or trade it.

### Q: Who can freeze accounts?

**A:** Only the wallet holding that token's Freeze authority can freeze.

### Q: Can a frozen account still receive the token?

**A:** No. A frozen account can't receive the token or send it out.

### Q: How do I unfreeze an account?

**A:** The wallet holding the Freeze authority can unfreeze from this same page at any time: set the action to **Unfreeze**.

### Q: Does freezing accounts affect the token's normal circulation?

**A:** It affects only the frozen accounts, not the token's overall circulation.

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
