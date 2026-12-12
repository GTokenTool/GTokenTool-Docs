---
description: Sweep BNB or BEP20 tokens from many wallets into one main address in a single run, so your assets are easy to manage in one place.
---

# Batch sweep

**GTokenTool**'s **batch sweep tool** pulls assets from many wallets into one. It targets a specific asset, accepts private keys for as many addresses as you have, and runs the whole sweep automatically, so scattered funds land in a single place. The point is simpler fund management: less admin, much faster consolidation, and almost no learning curve. It suits **Web3 investors, airdrop farmers, and asset managers** running a large set of wallets who want a tidier wallet fleet and an easy way to pull funds back in.

## Video tutorial

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Before you start

* The private keys of the source wallets you want to collect from, one per line.
* A receiving address, and the asset you want to collect.
* A small amount of native coin in each source wallet to cover gas.

## Steps

### 1. Set up the collection

Open [Batch sweep](https://gtokentool.com/collection?chainId=56). Leave the token address empty to collect the native coin. Enter the destination in **Collect to**, and leave **Amount per wallet** empty to send everything after keeping enough for gas.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Token address, collection target, and amount per wallet</p></figcaption></figure>

### 2. Import the source wallets

One private key per line, or separated by commas or spaces. Keys stay in page memory for local signing only; they are not uploaded or written to disk. Once imported, the page lists the wallets it recognized, with their balances.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>The imported wallets and their balances</p></figcaption></figure>

### 3. Start the collection and confirm in your wallet

Check the destination address and the number of wallets, then click **Start collection**. Each wallet pays its own gas, and any wallet without enough is skipped with the reason shown.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Check the details, then start the collection</p></figcaption></figure>

## Results and notes

* The tool moves assets from all the source wallets into a single receiving address.
* Keys are only used to sign locally. Use throwaway wallets set aside for collection, never a wallet holding long-term assets.
* Run a small test first to confirm the asset and the address are correct.

## FAQ

### Q: Which assets can I collect?

**A:** BNB on BSC and any BEP20 token. You can only collect one asset per run.

### Q: Can I recover funds if I enter the wrong address?

**A:** No. On-chain transactions are irreversible: once an address is submitted on-chain it cannot be withdrawn or changed. Double-check the receiving address before you start.

### Q: What are the fees?

**A:** Batch sweep on the EVM sites (BNB Chain, Ethereum, Base, and others) currently carries no platform service fee; you only pay each wallet's on-chain gas, so leave a little native coin in every wallet or the transaction fails. Collection on the Solana, TON, Sui, and Tron sites follows their own pricing, see [Service fees](../service-fees.md).

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the Gitbook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**

