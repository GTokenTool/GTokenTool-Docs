---
description: The full batch transfer flow on TON
---

# Batch transfer tokens on TON

**[Open the tool](https://ton.gtokentool.com/send)** <!-- tool-cta -->

The batch transfer tool sends TON or Jettons to many addresses in one go. Enter the token address, paste or upload the recipient list, check the preview, then sign each batch in your wallet. Each batch takes up to 100 addresses, the platform service fee is 0.02 TON per address, and on-chain gas is on top.

## Video tutorial

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Before you start

1. A Tonkeeper wallet ([Install the Tonkeeper wallet](install-the-tonkeeper-wallet.md)).
2. If you send TON, have the transfer amount plus gas ready. If you send Jettons, reserve gas as the page suggests; whatever is left over is refunded automatically.
3. A recipient list with address and amount columns. You can paste it, or use CSV, TXT or XLSX, and there is a **Download template** option.
4. Up to 100 addresses per batch, with a 0.02 TON per address platform service fee.
5. TON mainnet is the default; for testnet, add `?testnet` to the URL.

## Steps

### 1. Connect a wallet

Open the batch transfer page at [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), click **Connect wallet** in the top right, choose Tonkeeper and confirm.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Click Connect wallet in the top right to open Connect your TON wallet</p></figcaption></figure>

### 2. Choose what to send

* **TON:** leave the token address empty.
* **Other tokens (Jettons):** enter the token's master contract address and the page reads its name, symbol and decimals automatically.

<figure><img src="../.gitbook/assets/en-ton2-send-object.png" alt=""><figcaption><p>Asset to send: paste a Jetton master address in TOKEN ADDRESS (OPTIONAL) and TOKEN INFO reads back Name, Symbol and Decimals</p></figcaption></figure>

### 3. Enter the recipient addresses

There are three ways to do this; pick whichever you prefer:

* **Paste directly:** one address per line; commas or spaces work as separators too.
* **Upload a list:** CSV, TXT or XLSX with two columns, address and amount. There is a **Download template** option.
* **Paste addresses first, fill amounts later:** with a long list, enter the addresses only, then use **Uniform amount** on the right to fill them all in at once.

Each batch takes up to 100 addresses; anything larger splits into batches automatically.

### 4. Enter the amounts

Addresses and amounts line up row by row and must match in number:

* **Uniform amount:** enter one number for the whole batch and click **Apply to all**.
* **Random range:** enter a minimum and a maximum to generate a random amount for each address.

The valid row count shows at the top of both columns; addresses in the wrong format and rows without an amount are flagged in red. Fix them before continuing.

<figure><img src="../.gitbook/assets/en-ton2-send-list.png" alt=""><figcaption><p>Recipient addresses and Amounts line up row by row, both showing Valid 3, with Uniform amount and Apply to all 3</p></figcaption></figure>

### 5. Check the preview and send

**Pairing preview** lists every address, amount and status, row by row. Before signing, check:

* that the valid address count and total amount are right;
* that the service fee matches the number of addresses (0.02 TON each).

When it all adds up, click **Send** and confirm each batch in your wallet:

* Sending TON: one confirmation per batch, then it goes out.
* Sending Jettons: two confirmations per batch, first approving the batch contract for that batch's amount, then starting the distribution.

The batch contract reserves gas, and whatever is left over is refunded automatically.

### 6. Fees

* **Platform service fee:** 0.02 TON per address.
* **On-chain gas:** at whatever your wallet confirmation screen shows.
* **Example:** 100 addresses = 2 TON service fee (gas excluded), sent as a single batch.

## Results and notes

* After you confirm each batch in your wallet, the page shows the result per batch. You can check them in a TON explorer by transaction hash or recipient address.
* Lists over 100 addresses split into batches automatically, with one confirmation per batch; with Jettons, each batch needs an approval confirmation and a send confirmation.
* The service fee is based on the actual number of addresses, 0.02 TON each. Gas reserved by the batch contract is refunded automatically if unused.
* Addresses and amounts must line up row by row. Rows with mismatched counts or bad formatting are flagged in red, so fix them rather than sending anyway.

## FAQ

### Q: Is sending TON the same as sending Jettons?

**A:** The list and preview are the same, but Jettons need the batch contract approved for that batch's amount before the distribution starts, so each batch takes two confirmations. TON goes out directly in one confirmation.

### Q: What happens if my list has more than 100 addresses?

**A:** The tool splits it into batches of 100 addresses and asks you to sign them one batch at a time. The service fee is based on the actual number of addresses, 0.02 TON each.

### Q: Why does my wallet show a higher amount than the service fee?

**A:** The wallet confirmation covers the on-chain gas and the balance the batch contract needs to reserve, not just the platform service fee. Unused gas is usually refunded automatically.

### Q: Why do Jettons need two confirmations?

**A:** The first approves the batch contract for that batch's token amount; the second distributes the tokens to the addresses on the list. The send only completes once you confirm both.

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
