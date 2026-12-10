---
description: Launch a token on LetsBonk with a bundled buy, keeping the original video and spelling out the fees and address caps.
---

# Letsbonk token creation and bundled buy

This tool creates a token on LetsBonk and buys it in a bundle. It uses the same form as the PUMP token creation and bundled buy guide, so open [Pump launch and buy](https://sol.gtokentool.com/zh-CN/pump/bundle). The on-page guide and FAQ still treat LetsBonk separately: the guide's cap says Pump allows up to 16 imported addresses and LetsBonk **12**; the FAQ lists Pump at **0.02** SOL per address (LetsBonk **0.03**), with VIP at 0.001. The form's issue section says up to 12 addresses at 0.02 SOL each.

## Video tutorial

{% embed url="https://youtu.be/6ICoqC45aKA" %}

## Before you start

1. A computer or phone with a Solana wallet installed ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Enough SOL in the dev wallet for the first buy, the service fee, the Jito tip, and network fees, plus 0.08 SOL if you want to generate the token contract in advance.
3. Token name, ticker, description, and a logo (256×256 recommended).
4. **Fees and caps**: the form says **0.02 SOL** per address and up to **12** addresses. The FAQ separately lists LetsBonk at **0.03** SOL per address; the guide caps LetsBonk at **12** and Pump at **16**. Do not go past the cap shown on the page.

## Steps

### 1. Open the token creation page

Open: [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

The page title is **Pump launch and buy**. The PUMP token creation and bundled buy guide walks through the fields in more detail.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tAzERjp0Ek5xNCpaGrph/pump-bundle-01-full-unconnected.png" alt="Pump launch and buy page, wallet not connected"><figcaption><p>Enter the token details, upload an icon, and check the feature options, imported wallets, and issue section</p></figcaption></figure>

### 2. Fill in the token details and upload an icon

In **Token details**, enter the name, ticker, buy amount, and description, and choose SOL or USDC as the raise currency. Upload a logo under **Token icon**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/3xosoQq65EmltYG0vYgj/pump-bundle-02-token-fields.png" alt="Token details fields"><figcaption><p>Enter the token name, ticker, buy amount, and description</p></figcaption></figure>

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/MQysh8zQqU7qg6lFaD6j/pump-bundle-03-logo-upload.png" alt="Token icon upload area"><figcaption><p>Upload the token icon at the recommended size</p></figcaption></figure>

### 3. Turn on the options you need

**Add contact details**, **Chaos mode**, **Holder rewards**, and **Launch and migrate then buy** under **Feature options** are off by default. Turn one on only when you need it, and read the page notes first.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1PVtYcVnLvha9cTy9gQy/pump-bundle-04-options.png" alt="Feature options off by default"><figcaption><p>All feature options are off by default; read how fees and conditions change before turning one on</p></figcaption></figure>

### 4. Import wallets to buy first (optional)

Turn on **Buy first from imported wallets**, then add wallets and their buy amounts as the page prompts. The dev wallet pays the service fees.

{% hint style="warning" %}
Imported private keys are used for local signing only. Do not share them with anyone. Leave each imported wallet enough SOL for network fees.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/FCe5EqVWJ9XoavkE0xFu/pump-bundle-05-import-wallets-off.png" alt="Import wallets option switched off"><figcaption><p>Buy first from imported wallets is off by default; turn it on before adding addresses</p></figcaption></figure>

### 5. Check the fees and create the token

The issue section says: up to 12 addresses, all service fees paid by the dev wallet, 0.02 SOL per address. The on-page guide and FAQ list 0.03 SOL per address and a 12-address cap for LetsBonk. Before you connect the issue button reads **Connect**; after connecting, click **Create now** and confirm in your wallet.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bWut7cbUVoWEZUoD5DEs/pump-bundle-06-tip-and-fee.png" alt="Issue section fees and the on-page guide"><figcaption><p>Fees in the issue section, plus the address cap and service fee notes from the on-page guide (including the LetsBonk differences)</p></figcaption></figure>

Optionally expand **Add contact details** to enter a website, Telegram, and Twitter:

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/OSxelWcaBswGJ5utv2es/pump-bundle-07-contacts-empty.png" alt="Empty contact fields"><figcaption><p>Optional contact fields; leave the other feature options off</p></figcaption></figure>

## Results and notes

* The form's issue section says 0.02 SOL per address and up to 12 addresses; the FAQ separately lists LetsBonk at 0.03 SOL per address, and the guide caps LetsBonk at 12 and Pump at 16.
* Creation and buys go out as one Jito bundle: the whole bundle succeeds or fails.
* The PUMP token creation and bundled buy guide explains the fields in more detail.

## FAQ

### Q: What are the fees and address caps for LetsBonk?

**A:** FAQ: Pump 0.02 SOL per address (LetsBonk 0.03), VIP 0.001. Guide: Pump up to 16 imported addresses, LetsBonk 12. The form's issue section says up to 12 addresses at 0.02 SOL each.

### Q: Should I still read the Pump guide?

**A:** Yes. Compare against the PUMP token creation and bundled buy guide, which explains each field in more detail.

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
