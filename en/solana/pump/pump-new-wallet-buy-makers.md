---
description: Batch-create new addresses from a funding wallet and buy the token in sequence; Send back to main wallet is on by default.
---

# Pump new wallet buy (↑Makers)

**New wallet buy** batch-creates fresh Solana addresses, and one funding wallet tops up and buys the token from each of them. The buys run wallet by wallet, in sequence. With **Send back to main wallet** on (the default), the bought tokens go back to the main wallet, so the run only adds trading activity and independent buyer addresses, not holders. The fee at the bottom of the page shows **0.001 SOL**; the on-page guide separately says a service fee of **0.001 SOL per new wallet**.

## Before you start

1. A computer or phone with a Solana wallet installed ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. The funding wallet's private key (enter it only in **02 Wallet** on the official page; never send it to anyone or paste it into a chat).
3. The contract address of the token you want to buy.
4. Enough in the funding wallet to cover the funding buffer for each new address, the buy amounts, tips, service fees, and network fees, plus ATA rent when collecting is on.
5. **Fees**: the form footer says "Fee 0.001 SOL"; the guide says "service fee 0.001 SOL per new wallet". Bribe tip tiers **Default 0.0001** / **Fast 0.0003** / **Turbo 0.0008** SOL, or a custom value.

## Steps

### 1. Open the new wallet buy page

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

The page title is **New wallet buy**. Confirm **Solana Mainnet** in the top bar; **Connect** shows while you are disconnected. **Send back to main wallet** is on by default.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="New wallet buy page, wallet not connected, collect switched on"><figcaption><p>Full page before connecting: token to buy, funding wallet, buy parameters, and execution parameters; Send back to main wallet is on by default</p></figcaption></figure>

### 2. Choose the token and DEX

Under **01 Token to buy**, enter the token at the "Select or enter a token address" placeholder. DEX defaults to **Pump** (this guide does not change the dropdown).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Empty token and DEX form"><figcaption><p>Select or enter the address under token to buy; DEX shows as Pump</p></figcaption></figure>

### 3. Enter the funding wallet private key

Under **02 Wallet**, paste the funding wallet private key into the **Private key** field at the "Enter private key" prompt. Click **Refresh balance** to check the wallet address, SOL balance, and TOKEN balance (the empty state shows --).

{% hint style="warning" %}
Only enter private keys on the official page, and never send them to anyone or paste them into a chat. After entering one, refresh the balance before you continue.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Empty funding wallet private key input"><figcaption><p>Enter the funding wallet under Private key; the address and balances show -- until you do</p></figcaption></figure>

### 4. Set the buy parameters and the tip

Under **03 Buy parameters**:

* Addresses to buy from: presets of **4 / 40 / 100 / 500 / 1000**, or a custom wallet count.
* **Buy amount / Random**: with random off, enter one **Buy amount** (the site's default example is 0.00001 SOL).
* **Send back to main wallet**: left **on** in this guide. The page explains that with it on, the bought tokens return to the main wallet automatically, so the run adds trading activity and independent buyer addresses but not holders. To leave tokens in the new addresses and raise the holder count, see the Pump new wallet buy (↑Holders) guide (same tool, switch off).
* Bribe tip: **Default 0.0001** / **Fast 0.0003** / **Turbo 0.0008**, or a custom value.

### 5. Check the fee and start

Under **04 Execution parameters**, the unclicked button reads **Start**. The note under it (verbatim): the first click generates the new wallets and downloads a spreadsheet, and trading starts only after you confirm with a second click. The fee row shows **0.001 SOL**. There is no separate **Generate wallets** button on this page; the unclicked **Start** is the equivalent.

The on-page guide adds: a service fee of 0.001 SOL per new wallet, and a balance pre-check of "count × (0.009 or 0.006 funding buffer + buy amount + tip + service fee + 0.000005), plus ATA rent when collecting is on".

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Buy parameters, Start button, and fee"><figcaption><p>Set the number of addresses, the amount, the collect switch, and the bribe tip; check the note next to Start and the 0.001 SOL fee</p></figcaption></figure>

## Results and notes

* The buys run **in sequence** from the new wallets, not bundled in one block.
* With collecting on (the default), the tokens end up back in the funding wallet, so this tool does not raise your holder count.
* The first click on **Start** generates the new wallets and downloads a spreadsheet; trading starts after the second click confirms. Store the download safely; this guide shows no generated keys or submitted results.
* The on-page FAQ says no private key file is exported, while the note beside the button says the first click downloads a spreadsheet. Keep any local download safe yourself.

## FAQ

### Q: What changes with Send back to main wallet on or off?

**A:** On (the default on this page): tokens return to the main wallet automatically, which mainly adds activity and independent buyer purchases. Off: tokens stay in the new addresses, which can raise the holder count, and the system keeps a little SOL there. The Holders guide covers the off state.

### Q: What is the service fee?

**A:** The form footer says a 0.001 SOL fee; the guide says 0.001 SOL per new wallet. Make sure the funding wallet balance passes the page's pre-check.

### Q: Why is there no Generate wallets button?

**A:** The live site has no separate generate control. The note next to **Start** says the first click generates the new wallets and downloads a spreadsheet, and trading starts only after the second click.

### Q: Are the new wallet private keys exported?

**A:** The on-page FAQ says no: the new wallets are generated in the page on the spot, the log shows only addresses and hashes, and no private key file is exported. The note beside the button, though, says the first click downloads a spreadsheet. Keep any downloaded file safe yourself.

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
