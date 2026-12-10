---
description: Buy on the pump.fun bonding curve, migrate the token to PumpSwap, and keep buying from the new pool in the same Jito bundle.
---

# Pump migrate and buy

**Pump migrate and buy** buys on a completed pump.fun bonding curve, triggers the migration to PumpSwap, and keeps buying from the new pool, all in the same Jito bundle. The bonding curve and the new pool use separate wallet tables. A yellow notice states the address caps and who pays. While disconnected the main action is **Connect**, and the **Simulate result** and **Bundled buy** buttons do not appear (those labels only exist in the yellow notice and the guide). The fee at the bottom of the page is **0.005 SOL** (unit price); the guide says the service fee is charged on all wallets and paid once by the first new-pool wallet. The empty form has no DEX / PumpFun selector.

## Before you start

1. A computer or phone with a Solana wallet installed ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. The contract address of a token that is on the bonding curve and ready to migrate.
3. Bonding-curve and new-pool buying wallets with their buy amounts; the first new-pool wallet must be able to pay the Jito tip and the service fee, and it signs and sends the migration.
4. **Fees and caps**:
   * The yellow notice: up to **12** bonding-curve wallets; the new-pool cap drops as the bonding-curve count grows (**6 / 4 / 2** for 1-4 / 5-8 / 9-12 bonding-curve wallets). Both the Jito tip and the **0.005 SOL per wallet** service fee are paid by the **first new-pool wallet**; every wallet still needs its own buy amount and network fees.
   * The guide: service fee **0.005 SOL × all wallets (bonding curve + new pool, VIP 0.001)**, paid once by the first new-pool wallet inside the migration transaction; the Fee at the bottom of the page is the unit price.
   * Bribe tip tiers **0.0001 / 0.0003 / 0.0008** SOL.

## Steps

### 1. Open the Pump migrate and buy page

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

The page title is **Pump migrate and buy**. **Connect** is visible while you are disconnected.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="Migrate and buy page, wallet not connected"><figcaption><p>Full page before connecting: token to buy, bonding-curve and new-pool wallets, priority tip, and the yellow notice; the main action is Connect</p></figcaption></figure>

### 2. Enter the token to buy

Under **01 Token to buy**, enter the token address. The empty form on this page has no DEX / PumpFun selector (the tool is built for Pump).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="Empty token input"><figcaption><p>Enter the token you want to migrate and buy; there is no DEX dropdown</p></figcaption></figure>

### 3. Configure the bonding-curve buying wallets

Under **02 Bonding-curve buying wallet settings**, click **Import wallet** and enter buy amounts. Empty state: no wallets imported yet, click **Import wallet** to add. Refresh, delete all, transfer, and collect are also available.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="Empty bonding-curve wallet list"><figcaption><p>With an empty bonding-curve list, import wallets and enter buy amounts; see the yellow notice for the cap</p></figcaption></figure>

### 4. Configure the new-pool buying wallets

Under **03 New-pool buying wallet settings**, import wallets and enter buy amounts the same way. The first new-pool wallet pays the service fee and the Jito tip, and signs and sends the migration.

{% hint style="warning" %}
Make sure the first new-pool wallet holds enough SOL. Import private keys only on the official page, and never share them.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="Empty new-pool wallet list"><figcaption><p>New-pool wallet list; the first new-pool wallet covers the service fee and the tip and sends the migration</p></figcaption></figure>

### 5. Read the yellow notice and set the tip

Under **04 Priority tip**, pick a tier. Read the whole yellow notice (key points): the bonding-curve buys, the migration, and the new-pool buys are signed into one Jito bundle and run in that order, so the bundle lands together or fails together; up to 12 bonding-curve wallets; 6/4/2 new-pool wallets depending on the bonding-curve count; the Jito tip and the 0.005 SOL per wallet service fee are paid by the first new-pool wallet; **Simulate result** only simulates the whole bundle and does not broadcast.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="Priority tip and yellow notice"><figcaption><p>Bribe tip tiers with the yellow notice on address caps and who pays</p></figcaption></figure>

### 6. Simulate and bundle-buy after connecting

While disconnected, the form's main action is an unclicked **Connect**, and neither **Simulate result** nor **Bundled buy** is shown. The guide's how-to says: click **Simulate result** first to simulate the whole bundle on mainnet (no broadcast), then click **Bundled buy** once it looks right. After connecting, use the buttons that actually appear on screen and confirm in your wallet. The fee at the bottom shows **0.005 SOL** (unit price).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="Connect button and fee while disconnected"><figcaption><p>While disconnected you only see Connect and the 0.005 SOL fee; use the simulate and bundled buy buttons as the page shows them after connecting</p></figcaption></figure>

## Results and notes

* Bonding-curve buys, the migration, and new-pool buys sit in one bundle: all succeed or all fail.
* The yellow notice is the authority on caps and who pays; the Fee at the bottom is the unit price, so estimate the total with the guide's formula.
* While disconnected, the **Simulate result** and **Bundled buy** buttons do not appear.
* This guide shows no signed or submitted results.

## FAQ

### Q: How many wallets can the bonding curve and the new pool take?

**A:** Yellow notice: up to 12 on the bonding curve; the new pool takes 6 / 4 / 2 when the bonding curve has 1-4 / 5-8 / 9-12 wallets.

### Q: Who pays the service fee, and how is it calculated?

**A:** Yellow notice: the Jito tip and the 0.005 SOL per wallet service fee are paid by the first new-pool wallet. Guide: 0.005 SOL × all wallets (bonding curve + new pool, VIP 0.001), paid once inside the migration transaction; the Fee at the bottom is the unit price.

### Q: Why can't I see Simulate result?

**A:** With no wallet connected the form only shows Connect. The simulate and bundled buy labels live in the yellow notice and the guide; after connecting, use the buttons the page actually shows.

### Q: Is there a DEX selector?

**A:** The empty form has no DEX / PumpFun selector.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool may change, update, or withdraw this notice at any time at its sole discretion and for any reason, without prior notice.
>
> The information above is for reference only. GTokenTool does not recommend or guarantee any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries substantial risk. **Invest with caution.**
