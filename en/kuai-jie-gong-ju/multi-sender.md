---
description: An EVM batch transfer tool where each sending wallet has its own receiving address, signed locally and sent pair by pair.
---

# Multi-sender

**[Open the tool](https://www.gtokentool.com/en/sendertoken/many-to?chainId=56-many?chainId=56)** <!-- tool-cta -->

Multi-sender doesn't send from one wallet to a whole list. Sending wallet 1 goes to address 1, sending wallet 2 to address 2, and so on, paired by row. Each pair is signed and sent by its own source wallet, and you can use one amount for every pair or set the amount and pacing pair by pair. It's built for spreading the balances in a set of wallets out across a list.

## Before you start

1. The multi-sender page: [https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56).
2. The private keys of the sending wallets, one per line. Leave enough in each wallet for "transfer amount + service fee + gas".
3. Receiving addresses, one per line. The number of lines must match the number of private keys: private key line 1 goes with address line 1.
4. To send a token, have the ERC-20 / BEP-20 contract address ready. Leave the token address empty to send the chain's native coin.
5. This tool doesn't need a browser wallet connection; it signs with the private keys you enter.
6. The service fee is charged per wallet pair. On BNB Chain the page shows 0.0005 BNB per pair; on other chains it's priced in that chain's native coin, and the fee row at the bottom of the page is the final word.

## Steps

### 1. Enter the sending keys and the receiving addresses

Open the page and check that the network in the top right is BNB Chain (you can also open it with `?chainId=56`). An empty token address means BNB; enter a contract address to send that token.

On the left, **Sending addresses (private keys)**, enter one private key per line. On the right, **Receiving addresses**, enter one address per line. The two sides pair by row. With a lot of wallets, click **Upload pair file**: each CSV row is one pair of private key and receiving address, with an optional amount; if you're not sure of the format, click **Download template**.

The lists dedupe themselves when you leave the field, and the bottom shows "Sending wallets: N / Receiving addresses: N". Both numbers must match before you can continue.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Fill in the keys and addresses by row, then click <strong>Next</strong> (keys are redacted in this screenshot)</p></figcaption></figure>

### 2. Choose the amount mode and send interval

Click **Next** to open the **Confirm** page. Four numbers at the top give you the totals: assets, pairs, transfer total, and estimated gas.

* **Transfer amount**: fixed amount, full balance, keep a fixed balance, random range, or custom per row. With **Full balance**, the native coin keeps back the service fee and gas before sending; with **Custom per row**, fill in the **Amount** column in the table below.
* **Send interval**: none, fixed, or random. With no interval, up to 5 source wallets send concurrently per batch; with an interval, each transfer waits for the previous one to confirm.

The table lists each pair as **Sending wallet / Balance / Receiving address / Amount**. Pairs whose balance can't cover the transfer, service fee, and gas have the amount highlighted in red, with the reason underneath; click the refresh icon next to **Balance** to read it again.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>The confirm page: amount mode, send interval, and the pair-by-pair table</p></figcaption></figure>

### 3. Check the service fee and send

The service fee for the current chain is at the bottom of the page, for example "Fee: 0.0005 BNB per wallet pair" on BNB Chain, so 3 pairs cost 0.0015 BNB. When it all checks out, click **Send transactions**.

Each source wallet signs locally with its private key and broadcasts directly, so there's no clicking through confirmations in a browser wallet. You can click **Stop** partway through, which only stops the pairs still to come. Failed pairs can be retried on their own, and results export to CSV for reconciliation.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>The service fee per pair is shown at the bottom of the page; check it once more before sending</p></figcaption></figure>

## Results and notes

* Each pair first transfers the asset to the recipient, then pays the service fee as a separate transaction (when the chain's service fee is 0, only the transfer goes out). The source wallet pays gas on both.
* If the service fee fails, the tokens have already gone out. The results table flags that pair as service fee not sent; pay that one transaction and don't resend the whole pair.
* The same sending wallet can't appear twice, or concurrency will collide on nonce. If one wallet needs to send to many addresses, use the regular batch transfer.
* Sending ERC-20 needs no approve; the source wallet transfers the token straight to the recipient.
* Private keys stay in the current tab's memory for local signing only. They aren't uploaded and aren't written to the form draft.
* With **Full balance** for the native coin, room is left for the service fee and gas, so a wallet is never emptied to the point where it can't send.

## FAQ

### Q: How is this different from a regular batch send?

**A:** A regular batch send is one wallet to many addresses. Multi-sender pairs each sending wallet with its own single receiving address, so every transfer comes from a different source address.

### Q: Are private keys uploaded or saved?

**A:** No. Keys live only in the current tab's memory for local signing; they're never sent to a server and never saved to the form draft.

### Q: Do I need to approve first for tokens like USDT?

**A:** No. The source wallet transfers the token directly to the recipient without an approval; just leave enough of the chain's native coin in each source wallet for the service fee and gas.

### Q: Does one failed transfer affect the other wallets?

**A:** No. The other pairs keep sending, and the results table shows success, failure, and not processed separately. Retry only resends the unfinished pairs and never repeats the ones that already went through.

### Q: How is the service fee calculated?

**A:** Per pair, with no volume discount: 0.0005 BNB per wallet pair on BNB Chain, plus gas on both transactions of each pair, paid by the source wallet.

### Q: Which chains are supported?

**A:** Any EVM chain you can switch to in the network menu at the top right: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer, and more. Each chain prices the service fee in its own native coin, and after switching the fee row at the bottom of the page is the final word.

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
