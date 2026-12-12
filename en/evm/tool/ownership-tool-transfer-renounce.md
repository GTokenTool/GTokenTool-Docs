---
description: Read owner() on-chain, then hand contract ownership to a new address or renounce it permanently.
---

# Ownership tool: transfer or renounce contract ownership

**[Open the tool](https://www.gtokentool.com/en/tool/ownership?chainId=56)** <!-- tool-cta -->

The ownership tool reads the contract's `owner()` first, so the current owner is right in front of you before you decide who gets it or whether to give it up entirely. After you renounce, settings like fee changes, minting more and the blocklist stop working for everyone, including you. Both writes are simulated once before you sign.

## Before you start

1. Open the ownership tool: [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56) and switch the top bar to the network the token is on.
2. Have the **contract owner wallet** ready. Only the current owner can transfer or renounce; the page won't let any other wallet submit.
3. Before transferring, decide on the new owner address (a wallet you can manage long term). Before renouncing, confirm the marketing wallet and dividends have been paid out as expected.

## Steps

### 1. Enter the token address and read the current owner

In the **Token contract** card, enter the token address and click `Read owner`. Below the box the page shows the name, ticker and decimals the contract reports, so you can confirm the address is right; the next line reads `Current owner: 0x…`. If the contract has no `owner()` method, the page reports that the read failed.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>Reading owner(); the token info and current owner appear below the box</p></figcaption></figure>

When the connected wallet isn't the owner, a note under the card says "This wallet (0x…) isn't the contract's owner (0x…). Switch to the owner wallet to continue." and both action buttons stay gray.

### 2. Transfer ownership

In the **Transfer ownership** card, enter the new owner address, click `Transfer ownership` and confirm in your wallet. The status moves from simulating, to waiting for signature, to confirmed. In the screenshot the connected wallet isn't the contract owner, which is why the button is gray; it only becomes clickable with the owner wallet.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Enter the new owner address and submit the transfer</p></figcaption></figure>

### 3. Renounce ownership

The **Renounce ownership** card spells out the consequences first: confirm the marketing wallet and dividends have been paid before you renounce; fees only auto-swap once they reach the **Set threshold** amount, which may never happen if trading volume is low, liquidity is thin or too much supply has been burned, and after renouncing you can no longer lower that threshold. Tick `I understand renouncing ownership is permanent and can't be reversed`, then click `Renounce ownership` (owner wallet only, same as above).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>You can only submit the renounce after ticking the box</p></figcaption></figure>

## Results and notes

* After a transfer the owner is the new address. After a renounce the owner is the zero address, and clicking `Read owner` again shows "(ownership renounced)".
* Renouncing can't be undone. With no owner, admin methods like fee changes, minting more, limits and the blocklist stop working for everyone.
* Only the owner can submit either transaction. Other wallets see the notice and gray buttons; that's the page protecting you, not a bug.
* Both actions only cost on-chain gas. The page charges no service fee on top.
* The page simulates each write before submitting, so a failed simulation won't cost you gas.

## FAQ

### Q: Can I undo renouncing ownership?

**A:** No. Once the contract has no owner, nobody can call the admin methods, which is why buyers often treat it as a safety signal.

### Q: What if the page says I'm not the owner of this contract?

**A:** The connected wallet isn't the owner. Switch to the wallet that deployed or took over the contract, read the owner again and retry.

### Q: Why does reading the owner fail?

**A:** The contract may have no `owner()` method, or it uses a different permission model (multisig, AccessControl, a proxy admin). You can't transfer or renounce those with this tool.

### Q: Should I transfer first or renounce first?

**A:** If someone still needs to manage the contract, transfer it. If you want nobody to be able to change anything, renounce. You can transfer first and renounce later, but not the other way around.

## Connect with GTokenTool

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
