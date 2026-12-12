---
description: "Move native coins and tokens from several old wallets to a new address in one go: tokens first, native coin last."
---

# Migrate wallet assets

**[Open the tool](https://www.gtokentool.com/en/wallet/migrate?chainId=56)** <!-- tool-cta -->

Migrate wallet assets moves tokens and native coin from old wallets to a new address: scan the assets, review the list, then confirm the transfer. The native coin moves last, with enough left behind for gas.

## Before you start

1. An EVM wallet tools page: [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. The source wallet private keys, one per line. You can migrate several old wallets in one run.
3. A destination address: assets from every source wallet end up here.
4. If a source wallet holds only tokens and no native coin, have a wallet ready to pay gas on its behalf.
5. Service fee: 0.0001 BNB per token, plus on-chain gas.

## Steps

### 1. Enter the source keys and destination address

Put one private key per line in **Source wallet private keys**, and the new wallet address in **Destination address**. An address copied from the Binance withdrawal page pastes fine even without `0x`.

<figure><img src="../../.gitbook/assets/en-ft-migrate-form.png" alt=""><figcaption><p>Source wallet private keys and destination address</p></figcaption></figure>

### 2. Enable sponsored gas if you need it

If a source wallet holds only tokens and no native coin for gas, turn on **Sponsor gas from another wallet**. The sponsoring wallet simply sends the source wallet just enough native coin; the source wallet still signs its own transactions, and its private key never goes to the sponsor.

### 3. Set the scan filters and scan

* **Only migrate value ≥ (USD)**: 0 migrates everything. Tokens without a price quote are not filtered.
* **BNB to leave in each source wallet**: 0 leaves nothing behind; enter an amount if you want spare change left in the wallet.
* **Add token contracts**: paste contract addresses to add tokens the scan missed.
* **Include high-risk tokens**: airdropped junk tokens and honeypots are skipped by default; turn this on to migrate everything together.

Click **Scan assets** and the page lists each token with its balance, decimals, and service fee.

<figure><img src="../../.gitbook/assets/en-ft-migrate-scan.png" alt=""><figcaption><p>Review the asset list after scanning</p></figcaption></figure>

### 4. Review the list and migrate

Go through the assets you want to move. High-risk tokens are excluded by default; tick them back in once you have checked them. Then sign as prompted: tokens move first, native coin last.

## Results and notes

* One transaction per asset, with a service fee charged per token; the native coin moves last so every earlier transaction can cover its gas.
* The scan lists the tokens the address has interacted with, and each entry is verified on-chain; anything missing can be added by pasting its contract address.
* Private keys are used to sign locally in your browser and never uploaded. Use a wallet set aside for migration and replace it once you are done.
* High-risk tokens are skipped by default; test unfamiliar tokens with a small amount first.

## FAQ

### Q: How are assets found?

**A:** An indexer returns the tokens the address has interacted with, and each entry is then verified on-chain. Anything missing can be added by pasting its contract address.

### Q: Can I choose which tokens to migrate?

**A:** Yes, every row has a checkbox. High-risk tokens are excluded by default; tick them back in once you have checked them.

### Q: One transaction or several?

**A:** One per asset, with a service fee charged per token. The native coin moves last.

### Q: What if a source wallet has no BNB for gas?

**A:** Turn on **Sponsor gas from another wallet** and use a funded wallet to send the source wallet just enough native coin.

## Connect with GTokenTool

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
