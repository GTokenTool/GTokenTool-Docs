---
description: Buy tokens straight into the wallet addresses you enter, so they never pass through the funding wallet.
---

# Targeted buy tutorial

**[Open the tool](https://sol.gtokentool.com/en/airdropSection/buyToDesignatedAddress)** <!-- tool-cta -->

Targeted buy purchases the token straight into the wallet addresses you enter, one per line, so the tokens never land in the funding wallet first. You can pay with SOL, USDC, or USDT, and choose the venue yourself. Each buy carries a 0.001 SOL service fee, written into that buy transaction. The run tries every address in the list once, then stops.

## Before you start

1. A computer or a phone with a Solana wallet installed ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The address of the token to buy, and the wallet addresses that will receive it (one per line).
3. A funding wallet. This page imports it under **Funding wallet** with **Private key**; there is no button called local import. Never send your private key to anyone, and never expose it in chats or screenshots. This guide does not show a filled-in private key field.
4. Enough of the pay token in the funding wallet (SOL when the page opens, or USDC or USDT if you prefer), plus enough SOL for the 0.001 SOL service fee, network fees, and the rent to create a token account when a receiving address doesn't have one yet.
5. The old address `https://sol.gtokentool.com/en/airdropSection/buyToDesignatedAddress` redirects to the current entry.

## Steps

### 1. Open the targeted buy page and check the network

Open the targeted buy page: [https://sol.gtokentool.com/en/market/buyToDesignatedAddress](https://sol.gtokentool.com/en/market/buyToDesignatedAddress)

Click **Connect** in the top right to connect a wallet, and confirm the network is **Solana Mainnet**; the language switcher is set to English. All screenshots in this guide show the page before a wallet is connected.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Buy Into Target Wallets page with Connect and Solana Mainnet in the top right"><figcaption><p>Open the Buy Into Target Wallets page, click Connect, and confirm the network is Solana Mainnet</p></figcaption></figure>

### 2. Fill in the token to buy, and pick the pay token and DEX

Under **01 Buy token**, enter the token address in the **Token to buy** field; the placeholder reads "Enter token address".

Pay token options: native SOL (the default when the page opens), USDC, and USDT.

**DEX selection** defaults to Raydium CLMM when the page opens. The dropdown holds 10 items, in this order: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump website, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca. The in-page notes may say Pump.fun or Boop.fun; go by the menu labels in the steps. Once a DEX is selected, **Current route** shows the path from the pay token to the target token, with the matching venue badge.

The in-page notes state that slippage is fixed at 10% (1000 bps). There is no slippage input on this page.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Payment token and DEX Selection, first half of the dropdown"><figcaption><p>Payment token opens on SOL; DEX Selection opens on Raydium CLMM, and the top of the list covers Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, and pump.fun</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="Second half of the DEX Selection dropdown"><figcaption><p>The rest of the list adds pump.fun Swap, BoopFun, Moonit, Meteora (Believe), and Orca</p></figcaption></figure>

### 3. Import the funding wallet

Under **02 Funding wallet**, the field is **Private key**, the empty state shows a "Not imported" badge, and the input placeholder reads "Enter a Base58 private key". **Load wallet** on the right stays disabled until you import one. Once imported, you can see the wallet address, SOL balance, and TOKEN balance.

Only ever enter your private key on the official page, and never send it to anyone. The screenshots in this guide stay in the unimported state and do not show a filled-in private key.

The funding wallet pays everything: the 0.001 SOL service fee on each buy, network fees, and the rent when a receiving address doesn't have a token account yet.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Funding wallet: private key, Not imported badge, Import and check"><figcaption><p>The funding wallet is imported with a private key; before import it shows Not imported and Import and check stays greyed out</p></figcaption></figure>

### 4. Enter the wallet addresses that will receive the token

Under **03 Buy settings**, enter the receiving addresses in **Wallet addresses to receive the token**; the placeholder reads "One wallet address per line". Below it the page shows "One address per line · deduplicated count", starting at 0.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Wallet addresses to buy the token into, empty state"><figcaption><p>One address per line; the deduplicated count shows underneath</p></figcaption></figure>

### 5. Set the buy amount

By default **Buy amount · random** is off, and the single **Buy amount** field is 0.00001 SOL (a fixed value). Change it to what you actually need; don't keep the page default unless that is really all you want to buy.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Default fixed Buy Amount of 0.00001 SOL"><figcaption><p>Buy Amount · Random is off by default, and Buy Amount opens at 0.00001 SOL</p></figcaption></figure>

For a random amount, turn on **Buy amount · random** and fill in **Min** and **Max**. The in-page notes state that the random amount is drawn once, so every address in the run uses the same number; use a fixed amount when you need an exact size.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Min and Max fields after turning on Buy Amount · Random"><figcaption><p>Turn on Buy Amount · Random, then set a Min and a Max</p></figcaption></figure>

### 6. Click **Start** and watch the execution log

Under **04 Execution settings**, the button reads **Start** when idle, with "Fee 0.001 SOL" on the right. The **Execution log** columns are #, time, wallet address, and HASH. The empty state reads: "Every run shows up here with its wallet, time, and transaction hash."

After you click **Start**, the addresses are bought one by one in order. The run stops automatically after the last address; the in-page notes state that you can also stop it midway. A failed row is recorded in the log and the run moves on to the next address. Keep the page open until the task finishes. This guide has no screenshots of run results.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Execution: Start, Fee 0.001 SOL, empty Execution Log"><figcaption><p>Click Start; Fee shows 0.001 SOL, and the Execution Log shows its explainer text while empty</p></figcaption></figure>

## Results and notes

* Tokens go straight into the receiving addresses you listed; they are never routed through the funding wallet first.
* Each buy carries a 0.001 SOL service fee, written into that buy transaction, plus the Solana network fee. When a receiving address doesn't have a token account yet, the funding wallet also pays the rent to create it.
* Slippage is fixed at 10% (1000 bps) and cannot be changed on this page.
* Never send the funding wallet's private key to anyone, and don't expose it in screenshots.
* Keep the page open while the task runs. Every trade is a real on-chain transaction.

## FAQ

### Q: What does a targeted buy cost?

**A:** Each buy carries a 0.001 SOL service fee, written into that buy transaction, plus the Solana network fee. When a receiving address doesn't have a token account yet, the funding wallet pays the rent to create it.

### Q: Which tokens can I pay with, and which DEXs are supported?

**A:** The pay token is SOL, USDC, or USDT, with SOL as the default when the page opens. The DEX selection menu labels are Raydium AMM, Raydium CPMM, Raydium CLMM (default), Bonk, Pump website, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), and Orca. Slippage is fixed at 10%.

### Q: Is there a local import button on the page?

**A:** No. In the funding wallet area you see **Private key**, the "Not imported" badge, the "Enter a Base58 private key" placeholder, and **Load wallet**, which stays disabled until you import a key.

### Q: With a random amount on, does each address get a different amount?

**A:** No. The range is drawn once before the first buy, and every address in that run uses that number. Use a fixed amount when you need an exact size.

### Q: What happens if one address fails?

**A:** That row is marked as failed in the log and the run continues to the next address. The whole run ends only after the last address, or when you stop it midway.

### Q: Is the funding wallet's private key uploaded?

**A:** Only ever enter it on the official page. Never send it to anyone. This guide does not show a filled-in private key field.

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
