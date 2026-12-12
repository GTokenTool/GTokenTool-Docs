---
description: Export a Solana token's holder addresses and balances for free, filtered by holding rank or minimum balance, with no wallet connection.
---

# Solana token snapshot: export the holder list

**[Open the tool](https://sol.gtokentool.com/en/Token/Snapshot)** <!-- tool-cta -->

GTokenTool's token snapshot tool reads where a token's holdings sit at one moment in time, filters holder addresses by the criteria you set and exports them to an xlsx file. It's free and needs no wallet connection.

Snapshots are commonly used to distribute airdrops, settle voting power or reward lists, and to check holder concentration or identify large holders.

## Video tutorial

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## Before you start

1. The contract address (mint address) of the token you want to snapshot.
2. No wallet connection and no fee.

## Steps

### 1. Open the snapshot page and select mainnet

Open the [token snapshot](https://sol.gtokentool.com/en/Token/Snapshot) page and select **Main** (mainnet) as the network node. This feature needs no wallet.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-page.png" alt=""><figcaption><p>The snapshot page with Solana Mainnet selected</p></figcaption></figure>

### 2. Enter the token address

Paste the token address into **Token address**. Once it's recognized, the token's name and icon appear below; check that it's the token you mean to look up.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-token.png" alt=""><figcaption><p>Paste the token address and the holder filters appear</p></figcaption></figure>

### 3. Set the filters and click snapshot

In **Snapshot filters**, set the range to export:

* **Holder rank**: pick TOP100, TOP500, TOP1000, TOP2000 and so on, or enter the number of addresses to export in **Count**.
* **Minimum token holdings**: optional. When filled, only addresses holding at least that amount are kept.

When the settings look right, click **Snapshot now**.

### 4. Review and download the results

When the snapshot finishes, you can review the results on the page and download the data as an xlsx file (named wallets.xlsx by default) for airdrops or analysis.

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>Download the snapshot</p></figcaption></figure>

## Results and notes

* A download prompt and an xlsx file mean the snapshot is done.
* The data reflects a block height or moment in time; balance changes afterwards won't show up in the exported file. Take a new snapshot if you need current data.

## FAQ

### Q: Which token types does the snapshot tool support?

**A:** Every SPL-standard token: standard tokens, Token-2022 and dividend tokens.

### Q: Which addresses can I filter?

**A:** Top 100 to 10000 holders, or a minimum balance you set, so you can target exactly the users you need.

### Q: Can I export the results?

**A:** Yes, as an xlsx file that's handy for airdrop distribution or market analysis.

### Q: Is the snapshot data accurate?

**A:** It reflects one block height or moment in time. Past that point, balances can change.

### Q: Does the token snapshot tool cost anything?

**A:** It's free.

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
