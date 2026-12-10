---
description: What Solana account rent is, why you get it back, and how it relates to ATAs and tool service fees.
---

# Solana rent

Solana stores data in accounts. Using that storage means putting down **rent**, priced in SOL, and the amount depends on how much data the account holds.

## Key points

* The first time you receive a new mint, an **ATA (associated token account)** is usually created for you and locks up roughly **0.00204 SOL** in rent (the exact figure depends on the network and the account type).
* In most cases the rent is **refunded to the account owner when the account is closed**.
* Tools such as GTokenTool's [rent recovery](../wallet-management/solana-reclaim-rent.md) scan for token accounts you no longer need and close them to get the rent back (the platform service fee is charged on top).

## How it differs from the platform service fee

* **Rent:** an on-chain deposit for storage, refundable once the account is closed.
* **Platform service fee:** what the tool costs to use, charged as shown on each page.
* **Network fee:** what each transaction pays the network.

## FAQ

### Q: Why does creating a pool and a market suddenly need so much SOL?

**A:** On top of the platform fee, several program accounts have to be created and funded with rent (an OpenBook queue, the pool account, and so on). This is not a miner adding a surcharge; it is the cost of creating those accounts.

## Connect with GTokenTool

* **Telegram community:** [Join the official group](https://t.me/gtokentool)
* **Twitter (X):** [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs:** [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code:** [Visit the GitHub repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials:** [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool may change, update, or withdraw this notice at any time at its sole discretion and for any reason, without prior notice.
>
> The information above is for reference only. GTokenTool does not recommend or guarantee any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries substantial risk. **Invest with caution.**
