---
description: Write text or hex data into transaction calldata, from one wallet or from many in a batch.
---

# EVM inscriptions: write a string into transaction data

**[Open the tool](https://www.gtokentool.com/en/tool/inscriber?chainId=56)** <!-- tool-cta -->

Inscribing doesn't call a mint contract. It puts a chunk of UTF-8 text or hex data into the transaction calldata exactly as written, sends it to the current wallet itself and attaches 0 native coin. A confirmed transaction only means the data is on-chain; whether the inscription counts is up to the indexer for that protocol.

## Before you start

1. Open the inscriber: [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56) and switch the top bar to the network you want the data on.
2. Prepare the content: plain text, BSC-20 style JSON, or raw hex calldata. Each inscription is capped at 64 KB, and longer content burns more gas.
3. For a single wallet, just connect it. A multi-wallet batch needs wallets imported or generated in the local wallet vault first. The only cost is on-chain gas; there's no platform fee.

## Steps

### 1. Pick a template or type the content

Use the toggle at the top right of the **Inscription Data** card to switch between `Text` and `Hex`. The `Inscription Template` dropdown offers **BSC-20 Mint Template** plus plain-text and custom JSON presets; click `Use Template` to drop one into the content box, then edit as needed. The byte count updates live under the box, for example `59 bytes · 64 KB max`.

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Fill in a template or type your own content; the byte count shows below</p></figcaption></figure>

The page encodes as UTF-8 exactly as entered. It doesn't reorder JSON or pad anything: what you type is what goes on-chain.

### 2. Check the transaction preview

The **Transaction Preview** panel on the right lists everything that matters before you sign: sending wallet, recipient (the current wallet itself), attached amount `0 BNB`, wallet balance, estimated gas and gas usage, plus the final calldata and content hash.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>Check the final calldata and estimated gas before signing</p></figcaption></figure>

Click `Copy` at the top right of the calldata to keep a copy for your records, and make sure the content hash matches the data you checked elsewhere.

### 3. Open the advanced settings if you need them

**Advanced settings** covers `Gas Price (Gwei)` (leave blank for automatic), `Gas Limit` (leave blank to auto-estimate), `Runs per Wallet` (1-50) and `Min Delay (seconds)` / `Max Delay (seconds)`. Batch mode also has `Concurrent wallets` (1 to 5; the default of 1 runs them one at a time).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Advanced settings: gas, run count, delay and concurrency</p></figcaption></figure>

### 4. Review and inscribe

Click `Review and Inscribe`. The **Confirm Inscription Transaction** dialog shows the wallet, chain, recipient, attached amount, data size and the full payload about to be written. If it all checks out, click `Sign and Send` and confirm in your wallet.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>The confirmation dialog lists the wallet, chain, data size and full payload</p></figcaption></figure>

## Results and notes

* Once the transaction confirms, the data lives in its calldata. **Local Execution History** records the hash and status; click `Copy Records` to export them for checking.
* A successful inscription is not a successful mint. Whether the ticker is new, the total supply and holder balances are all computed by that protocol's indexer, and this page doesn't pretend to know them.
* For a given wallet the tool reads the pending nonce and broadcasts back-to-back at nonce + 1, then waits for all the receipts together. If another tab in the same browser is already inscribing, the page blocks a second run.
* Batch mode signs one at a time with wallets from the encrypted local vault; private keys are never uploaded. Tick **Continue with other wallets after a failure** to skip a failed wallet and keep going.
* Content on-chain can't be changed, so compare the calldata and hash once more before you submit.

## FAQ

### Q: Why is the recipient the current wallet itself?

**A:** These inscriptions have no mint contract; the data is the transaction. A transaction to yourself moves no funds, it just writes calldata on-chain.

### Q: Do I need to enter a contract address?

**A:** No. The tool builds an ordinary EVM transaction, so all you need is the content, a wallet and a network.

### Q: Do I have to confirm each wallet in batch mode?

**A:** No. Batch mode signs locally with the vault wallets and sends one by one, in order or at the concurrency you set. Private keys stay local and are never uploaded.

### Q: How much data fits in one inscription?

**A:** 64 KB per inscription. Bigger content means bigger calldata and higher gas, and anything over the limit is flagged right under the input box.

## Connect with GTokenTool

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
