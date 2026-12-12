---
description: Create a token on Pump.fun and put the dev wallet's first buy and the buys from imported wallets into one Jito bundle.
---

# PUMP token creation and bundled buy

**[Open the tool](https://sol.gtokentool.com/en/pump/bundle)** <!-- tool-cta -->

Open the **Pump launch and buy** page, enter your token details, and upload a logo. The tool creates the pump.fun token, makes the dev wallet's first buy, and optionally buys from a set of imported wallets, all in the same Jito bundle. The bundle is atomic: everything lands or nothing does. Before you connect a wallet the button at the bottom of the page reads **Connect**; the create button and the bribe tip tiers only appear after you connect.

## Video tutorial

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Before you start

1. A Solana wallet ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)). Confirm the network in the top bar is **Solana Mainnet**.
2. Enough SOL in the dev wallet to cover the **Buy amount** first buy, the platform service fee, the Jito tip you set after connecting, network fees, and optionally **Generate the token contract in advance** (0.08 SOL).
3. Token name, ticker, description, and a logo (256×256 recommended; png / jpg / jpeg / gif).
4. If you turn on **Buy first from imported wallets**, have those wallets and their buy amounts ready. Never paste a private key into a chat or a document.
5. **Fees (whatever the page shows when you use it)**: the issue section states **0.02 SOL** per address, paid by the dev wallet. The on-page guide also lists VIP at 0.001, and 0.1 SOL flat once **Launch and migrate then buy** is on. The guide's address cap says Pump allows up to 16 imported addresses and LetsBonk 12, while the form's issue section says "up to 12 addresses". Where they disagree, go with what the page shows at the moment you submit.

## Steps

### 1. Open the Pump launch and buy page

Open: [https://sol.gtokentool.com/en/pump/bundle](https://sol.gtokentool.com/en/pump/bundle)

The page title is **Pump launch and buy**. Click **Connect** in the top right and confirm the network is **Solana Mainnet**. The language switcher is set to Chinese.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Pump launch and buy page, wallet not connected"><figcaption><p>Full page before connecting: token info, token logo, features, other wallet buy parameters, token contract, and launch; the launch button reads Connect</p></figcaption></figure>

### 2. Fill in the token details and pick the raise currency

In **Token details**, fill in:

* **Token name**
* **Ticker**
* **Buy amount (SOL)**: the first buy the dev wallet makes in the launch transaction. The page notes that every pump token goes into liquidity, so you can buy a slice up front as long as the dev wallet holds enough.
* **Description**
* **Raise currency**: SOL or USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Token details fields"><figcaption><p>Token Info: name, symbol, purchase amount, and description, with SOL or USDC for the raise</p></figcaption></figure>

### 3. Upload the token icon

Drag a logo into **Token icon** or click to upload. 256×256 px is recommended; png, jpg, jpeg, and gif all work. If the upload fails, try switching networks.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Empty token icon upload area"><figcaption><p>Token Logo upload area: drag a file in or click to upload, 256 x 256 px recommended</p></figcaption></figure>

### 4. Turn on the options you need

Everything in **Feature options** is off by default:

* **Add contact details (optional)**
* **Chaos mode**
* **Holder rewards**
* **Launch and migrate then buy**

On your first run, leave the last three off until you understand how they change fees and first-buy requirements. Turning on **Add contact details** lets you fill in the website, Telegram, and Twitter fields.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="All feature options off"><figcaption><p>Features: add social links, Mayhem mode, cashback rewards, and launch and migrate buy, all off by default</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="Empty contact fields after expanding"><figcaption><p>Add Social Links expanded: official website, Telegram, and Twitter fields</p></figcaption></figure>

### 5. (Optional) Buy first from imported wallets

Under **Buy settings for other wallets**, turn on **Buy first from imported wallets**, then add wallets and their buy amounts as the page prompts. The dev wallet pays the service fees.

{% hint style="warning" %}
Imported private keys are only used to sign locally in your browser. Do not send a private key to anyone, and keep it out of tutorial screenshots and chats. Leave each imported wallet some SOL for network fees instead of using up the whole balance.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="Buy first from imported wallets switched off"><figcaption><p>Other Wallet Buy Parameters: Import Other Wallets for Priority Purchase is off</p></figcaption></figure>

### 6. Check the fees and contract options, then create

**Token contract** offers **Generate the token contract in advance (0.08 SOL)**. The issue section states: up to 12 addresses, all service fees paid by the dev wallet, 0.02 SOL per address.

While you are not connected the issue button reads **Connect**. After connecting, pick a bribe tip tier as the page's how-to section describes (the guide's examples: 0.0001 / 0.0003 / 0.0008, or a custom value), review the whole setup, click **Create now**, and confirm the signature in your wallet. The result dialog shows the contract address and other details (this guide does not include screenshots of signed results).

The address cap in the on-page guide and the "up to 12 addresses" text in the form may not match. Go with the wording on the page before you submit.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="Issue section fees and the on-page guide"><figcaption><p>Token Contract and Launch cards, plus the address cap, service fee, and Jito tip rows from the on-page guide</p></figcaption></figure>

## Results and notes

* Creation and buys go out as one Jito bundle: the whole bundle succeeds or the whole bundle fails. The guide states that if it never lands, nothing is charged for the create, the buys, the service fee, or the tip.
* Save the token contract address from the result so you can check it on Solscan or Pump.fun.
* Renounced or hard-coded metadata (name, ticker) is hard to change after creation, so check it again before you submit.
* **Chaos mode**, **Holder rewards**, and **Launch and migrate then buy** change fees and first-buy requirements. Read the page notes before turning them on.

## FAQ

### Q: Do the other wallets buy at the same time?

**A:** Yes. Token creation, the dev wallet's first buy, the service fee, and the tip all go out in the same bundle, with the imported wallets' buy orders grouped right behind. The page notes that the bundle is submitted to several Jito block engines at once.

### Q: How many addresses can one launch include?

**A:** The form's issue section says up to 12 addresses. The on-page guide says Pump allows up to 16 imported addresses and LetsBonk 12. Go with what the page shows while you are operating, and stay under the limit you see.

### Q: How is the service fee calculated, and who pays it?

**A:** The issue section shows 0.02 SOL per address, paid by the dev wallet. The page FAQ also lists VIP at 0.001, 0.1 SOL flat once **Launch and migrate then buy** is on, and another 0.08 SOL to generate the contract in advance.

### Q: What is the buy amount at creation?

**A:** It is the dev wallet's first buy. The dev wallet balance has to cover that buy, the service fee, the Jito tip, and network fees.

### Q: Am I charged if the bundle fails?

**A:** Per the page guide the bundle is atomic: if it never lands, nothing is charged for the create, the buys, the service fee, or the tip.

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
