---
description: Use the withdraw authority wallet to collect Token-2022 transfer fees that were withheld in holder accounts into your own account.
---

# How to withdraw SPL Token-2022 transfer fees

With Token-2022 tokens that use the transfer fee extension, the fee charged on each transfer doesn't land with you; it's withheld in the holder's account. The fee withdrawal tool scans those withheld balances and collects them into a token account owned by the withdraw authority wallet.

This tool only works with Token-2022 tokens that have the transfer fee extension. Standard SPL tokens, older tokens and Token-2022 tokens without the fee extension are rejected as soon as you load the address: they don't withhold fees, so there's nothing to withdraw. To create a fee token, see the [Solana SPL Token 2022 fee token creation tutorial](create-a-solana-spl-token-2022-fee-token.md).

## Before you start

Check two things first:

* **The connected wallet must be the token's current withdraw authority** (withdraw withheld authority). If the withdraw authority was revoked or never set, the withheld fees can't be released and stay in the holder accounts for good; the transfer fee config itself can also only be changed by the wallet holding the authority.
* **The wallet needs at least 0.052 SOL.** The tool has to pay the network fee and priority fee before it starts scanning, and the 0.05 SOL service fee is attached to the last withdrawal transaction.

## Steps

### 1. Select the token

Open **Fee withdrawal** and pick a Token-2022 token from the wallet's token list, or paste the address directly. The page reads the mint on-chain and checks whether it carries a transfer fee config.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Paste the token address and click Load Token</p></figcaption></figure>

### 2. Connect the wallet that holds the withdraw authority

Connect the wallet holding the withdraw authority. The withdraw authority address shown on the page should match the connected wallet address.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>Withdraw authority matches the connected wallet address</p></figcaption></figure>

### 3. Scan and withdraw

Click scan and confirm the withdrawal. The tool scans every token account of that token for withheld balances (pool vaults and program accounts included), packs only the accounts with a withheld amount above 0 into transactions, and shows how many accounts it hit.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Click scan and withdraw</p></figcaption></figure>

* Each transaction carries at most 30 accounts. All transactions share one blockhash, so you sign once and they go out and get confirmed one after another.
* Withheld fees land in the associated token account for that token under your name. If the account doesn't exist, it's created in the first transaction for about 0.00204 SOL rent, which comes back when you close the account later.
* The page ends with a link to the last transaction.

## How to read the results

* Withdrawing doesn't mint tokens or change the total supply: the fee was already deducted from the payer on each transfer, and withdrawing only moves the withheld balance into your account.
* The real amount may not match transfer amount × fee rate: the rate is set by the basis-point fee plus a per-transfer cap, the withheld balance piles up across many transfers, and it may span fee changes.
* "No fees to withdraw" usually means no transfer has happened since the transfer fee was enabled, or you've already withdrawn. Transfers into pool or program accounts are taxed as well and count toward the withheld balance.
* You can't withdraw fees to another wallet: the withdrawal transaction is signed by the authority wallet and only pays into its own token account. To send the fees elsewhere, transfer the withdraw authority to that address first.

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
