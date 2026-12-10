---
description: The same New wallet buy tool with Send back to main wallet off, leaving tokens in the new addresses to raise the holder count.
---

# Pump new wallet buy (↑Holders)

This page covers **New wallet buy** with **Send back to main wallet** switched **off**: the bought tokens stay in the new addresses, which adds trading activity and independent buyer addresses while also raising the holder count. For the collect-on setup (the default), see the Pump new wallet buy (↑Makers) guide. Open [New wallet buy](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers). The fee at the bottom of the page shows **0.001 SOL**; the guide says a service fee of **0.001 SOL per new wallet**.

## Before you start

1. A computer or phone with a Solana wallet installed ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. The funding wallet's private key (enter it only on the official page).
3. The contract address of the token you want to buy.
4. Enough in the funding wallet to cover the funding buffer, buy amounts, tips, service fees, and network fees; with collecting off, the system also leaves a little SOL in each new address.
5. **Fees**: a **0.001 SOL** fee; the guide's "service fee 0.001 SOL per new wallet". Bribe tip tiers **0.0001 / 0.0003 / 0.0008** SOL.

## Steps

### 1. Open New wallet buy

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

The page title is **New wallet buy**. Switch **Send back to main wallet** off to get the setup described on this page.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="New wallet buy page with collect switched off"><figcaption><p>Here Send back to main wallet is off, so the tokens stay in the new addresses</p></figcaption></figure>

### 2. Choose the token and DEX

Under **01 Token to buy**, enter the token address; DEX defaults to **Pump**. These controls do not change with the collect switch.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Token and DEX"><figcaption><p>Enter the token to buy; DEX shows as Pump</p></figcaption></figure>

### 3. Enter the funding wallet

Under **02 Wallet**, enter the **Private key**, then use **Refresh balance** to check it.

{% hint style="warning" %}
Only enter private keys on the official page. With collecting off, the new addresses hold tokens and reserved SOL, so take extra care of the spreadsheet the first **Start** may download.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Empty funding wallet input"><figcaption><p>Funding wallet private key field; the address and balances show -- while empty</p></figcaption></figure>

### 4. Switch collecting off and set the parameters

Under **03 Buy parameters**, set the number of addresses and the buy amount, and set **Send back to main wallet** to **off**. The page explains that with it off, the bought tokens stay in the new addresses, which adds trading activity and independent buyer addresses while raising the holder count, and the system keeps a little SOL there for later trades or collection. Pick a bribe tip tier.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Buy parameters with collect off"><figcaption><p>Send back to main wallet is off; check the buy amount and the bribe tip</p></figcaption></figure>

### 5. Generate and confirm with Start

The live site has **no** **Generate wallets** button. The unclicked **Start** is the equivalent control. The note beside it (verbatim): the first click generates the new wallets and downloads a spreadsheet, and trading starts only after you confirm with a second click. The fee is **0.001 SOL**.

The on-page FAQ also asks whether the new wallets' private keys are saved and answers no: the new wallets are generated in the page on the spot, the log shows only addresses and hashes, and no private key file is exported. The note beside the button, though, says the first click downloads a spreadsheet.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="Unclicked Start button and spreadsheet note"><figcaption><p>The unclicked Start button and the note about the first click generating new wallets and downloading a spreadsheet; this guide does not click it</p></figcaption></figure>

## Results and notes

* The difference from the Makers guide is the **Send back to main wallet** switch.
* With collecting off, the holder count grows, and each new address keeps a little SOL for later trades or collection.
* The on-page FAQ says no private key file is exported, while the button note says the first click downloads a spreadsheet; keep the local download safe yourself.

## FAQ

### Q: How is this different from the Makers guide?

**A:** Only the collect switch: Makers has it on by default (tokens return to the main wallet); here it is off (tokens stay in the new addresses). Fees, DEX, and the Start button logic are the same. See the Makers guide for details.

### Q: Is there a Generate wallets button?

**A:** No. Use **Start**: the first click generates the wallets and downloads a spreadsheet, and the second click confirms and starts trading.

### Q: Are the private keys exported or not?

**A:** The FAQ says no private key file is exported; the button note says the first click downloads a spreadsheet. Keep any downloaded file safe yourself.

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
