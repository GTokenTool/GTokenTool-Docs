---
description: Free, fast, and all in one place. Check the balances of many wallet addresses at once and export the results, whether you are managing your own assets or a team's.
---

# Batch check wallet balances

**GTokenTool**'s **batch balance checker** is a fast way to take stock of on-chain assets: it verifies what many addresses hold in one pass. It queries a large number of addresses at once, covers native and token balances, and keeps results live and exportable. Instead of opening wallet after wallet by hand, you get an accurate, efficient inventory. It is built for **Web3 investors, airdrop hunters, and fund management teams** running many accounts who need one view of everything they hold and faster decisions about where funds go.

## Before you start

* A list of the wallet addresses to check, one per line.
* The right network. The tool is read-only and never sends a transaction.

## Steps

### 1. Paste the addresses and choose what to check

Open [Batch check balances](https://gtokentool.com/batchCheckBalance?chainId=56) and paste your addresses into the list. Newlines, commas, semicolons, and spaces all work as separators, and duplicate addresses are removed automatically. Leave the token address empty to check the native coin.

<figure><img src="../.gitbook/assets/en-ft-balance-list.png" alt=""><figcaption><p>Paste the addresses and confirm the valid count; the token address can stay empty</p></figcaption></figure>

### 2. Click **Check balance**

All the addresses go out in a single batch request, and the results list each address with its native coin or token balance.

<figure><img src="../.gitbook/assets/en-ft-balance-result.png" alt=""><figcaption><p>Results: address, balance, and total</p></figcaption></figure>

### 3. Export or keep going

You can export the results as a spreadsheet, or carry them straight into a batch transfer to distribute funds.

## Results and notes

* Native coin and token balances are read in bulk, and reads cost nothing.
* Results export to a file, which makes checking an airdrop list easy.
* Addresses in the wrong format are skipped or flagged in red.

## FAQ

### Q: Which assets can I check?

**A:** You can check token balances across multiple public chains.

### Q: Why does an address show a balance of 0?

**A:** Either the address really holds nothing, or the token contract was entered incorrectly.

### Q: Does it use gas or cost a fee?

**A:** Checking balances is a read-only on-chain call. It uses no gas and costs nothing.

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
