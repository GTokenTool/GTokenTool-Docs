---
description: Revoke the mint, freeze and metadata update authorities on a Solana token. Revoked authorities can't be restored.
---

# Solana authority management (mint, freeze, revoke)

**[Open the tool](https://sol.gtokentool.com/en/Token/management/actions/permission)** <!-- tool-cta -->

This tutorial shows how to use GTokenTool to revoke three Solana token authorities: mint, freeze and metadata update. Once revoked, those settings are locked in and even the project team can't change them, which is a step many projects take before opening trading or building trust with their community.

* **Revoke mint authority**: locks the total supply, so no more tokens can ever be minted.
* **Revoke freeze authority**: no holder's tokens can be frozen after this.
* **Revoke update authority**: locks the token details (name, icon and so on), so they can't be changed later.

{% hint style="success" %}
Tokens launched on GTokenTool with a Logo uploaded carry all three authorities. Tokens issued on other platforms may carry only two, or one. Whichever platform created the token, you can still revoke authorities with GTokenTool.
{% endhint %}

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Before you start

1. The Solana wallet that holds the authority on that token. Only the wallet currently holding an authority can sign the revocation.
2. Enough SOL in the wallet to cover fees (the page shows a 0.05 SOL service fee).
3. The token address you want to work with.

## Steps

### 1. Open the revoke authority page and connect your wallet

Open the authority management page: [https://sol.gtokentool.com/en/Token/management/actions/permission](https://sol.gtokentool.com/en/Token/management/actions/permission)

Connect your wallet and select **Main** (mainnet) as the network node.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-connect.png" alt=""><figcaption><p>Permission Management with Solana Mainnet selected and Connect in the header</p></figcaption></figure>

### 2. Enter the token address and load it

Enter the token address in **Token address** and load it. The page shows the token details (name, token standard, total supply), and the **Authority control** section below lists all three options: revoke freeze authority, revoke mint authority and revoke update authority.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-loaded.png" alt=""><figcaption><p>Token loaded, showing the token info and the Permission rows</p></figcaption></figure>

### 3. Check whether you hold each authority

If an authority shows as a toggle you can switch, the connected wallet holds it and you can revoke it.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Authority still active</p></figcaption></figure>

If an authority reads as revoked, the connected wallet doesn't hold it and you can't touch it. You can only revoke authorities you hold.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-revoked.png" alt=""><figcaption><p>Revoked freeze and mint authority, and no update permission</p></figcaption></figure>

### 4. Select the authorities to revoke and confirm

Switch on the toggle for each authority you want to revoke, then click the confirm button (currently **Confirm and sign**). Your wallet opens a transaction prompt; confirm it and the page reports success.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Confirm in your wallet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>Success message</p></figcaption></figure>

{% hint style="warning" %}
The confirm button stays disabled until at least one authority toggle is switched on.
{% endhint %}

## Results and notes

* Once the page reports success, reload the token and the revoked authorities show as revoked.
* Revocation is permanent and can't be undone. Double-check your selection before you confirm.
* Revoking authorities doesn't affect normal trading or transfers of the token.

## FAQ

### Q: Can I restore a token authority after revoking it?

**A:** No. Once revoked, the change is permanent and can't be undone.

### Q: Why revoke authorities?

**A:** Revoking them makes the project more transparent and builds trust with the community.

### Q: Which authorities matter most?

**A:** Usually Mint and Freeze, since they govern the token supply and the safety of holder accounts.

### Q: Will revoking authorities affect trading?

**A:** No. Normal trading and transfers of the token are unaffected.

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
