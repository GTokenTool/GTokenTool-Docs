---
description: Snapshot and filter token holders in seconds, so you can plan market cap management or run a large-scale airdrop campaign on reliable data
---

# Token snapshot

**The GTokenTool token snapshot tool** is built for project teams, developers and community managers who need every holder address and its balance at a specific block height. It's **fast, stable and easy to use, with fully transparent data**, and it exports the on-chain breakdown in one go. Use it for airdrops, allowlist screening, holder dividends and community governance votes.

## Before you start

* Have the token contract address ready.
* Decide how many holders you need, and whether to set a minimum balance.
* The tool is read-only, so you don't need to connect a wallet.

## Steps

### 1. Pick the network and enter the token

Open [Token snapshot](https://gtokentool.com/tool/snapshot?chainId=56), switch the top bar to the network the token is on and paste the contract address. `Minimum balance` and `How many to collect` are optional.

<figure><img src="../.gitbook/assets/en-snap-token.png" alt=""><figcaption><p>Enter the token address; the minimum balance and count are optional</p></figcaption></figure>

### 2. Click **Build snapshot**

The request pulls every holder address and balance and lists the results below.

<figure><img src="../.gitbook/assets/en-snap-result.png" alt=""><figcaption><p>Results: holder addresses and balances</p></figcaption></figure>

### 3. Narrow the list if you need to

`Minimum balance` drops dust addresses and `How many to collect` caps the size; change either one and run the snapshot again. The table shows the first 100 and the export has all of them.

<figure><img src="../.gitbook/assets/en-snap-table.png" alt=""><figcaption><p>Every row is an address and its balance</p></figcaption></figure>

### 4. Export the snapshot

Once the list looks right, click `Download CSV`, or `Copy address list` / `Copy addresses and balances` if you just need the text.

<figure><img src="../.gitbook/assets/en-snap-bottom.png" alt=""><figcaption><p>The list ends at the count you set; Download CSV exports it all</p></figcaption></figure>

## Results and notes

* The snapshot exports holder addresses and balances as they stand right now, which is what airdrop lists are built from.
* The results are on-chain data. Reading them costs nothing.
* Double-check the token address before you export.

## FAQ

### Q: What does token snapshot do?

**A:** It captures every holder's balance at a chosen block height, for airdrops, dividends, allowlist counts and similar work.

### Q: Which tokens are supported?

**A:** Every standard BEP20 token on BSC. Enter the contract address and you can snapshot it.

### Q: Does snapshotting need an approval or gas?

**A:** No. It's a read-only on-chain query. Nothing is transferred, nothing is written on-chain, and there's no fee at all.

### Q: Are the results accurate?

**A:** Yes. The data is read straight from the block, and you can cross-check it on BscScan.

### Q: Can I export the results?

**A:** Yes, as a CSV with the wallet address and balance of every holder, ready to paste into a batch send.

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
