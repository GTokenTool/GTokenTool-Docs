---
description: Rút phí đã thu của Token-2022.
icon: lock
---

# Rút phí SPL Token-2022

For Token-2022 mints with the transfer-fee extension, fees collected on each transfer are not paid out immediately — they stay withheld in each token account. The fee-withdraw tool scans those withheld balances and moves them into the withdraw-authority wallet’s token account.

This tool only works for Token-2022 mints with the transfer-fee extension. Standard SPL tokens, older tokens, and Token-2022 mints without the fee extension will show as unsupported when you load the address: they do not withhold fees, so there is nothing to withdraw. To create a fee token, see [Solana tạo token SPL Token-2022 có phí](token-2022-creation.md).

## Before you start

Confirm two things:

* **The connected wallet must be the token’s current withdraw withheld authority.** If that authority was revoked or never set, withheld fees cannot be released and stay in holder accounts; only the current authority wallet can change the transfer-fee config.
* **The wallet should hold at least 0.052 SOL.** The tool pays network and priority fees before scanning; the 0.05 SOL service fee is attached to the last withdraw transaction.

## Các bước

### 1. Select the token

Open **Fee withdraw**, pick a Token-2022 mint from your wallet list, or paste the mint address. The page reads the mint on-chain and checks for a transfer-fee config.

### 2. Connect the withdraw-authority wallet

Connect the wallet that holds withdraw authority. The withdraw-authority address shown on the page should match the connected wallet.

### 3. Scan and withdraw

Click scan and confirm withdraw. The tool scans withheld balances on every token account for that mint (including pool vaults and program accounts), packs only accounts with withheld amount > 0 into transactions, and shows how many accounts were hit.

* Each transaction includes at most 30 accounts. All transactions share one blockhash; after a single signature they are sent and confirmed one by one.
* Withheld fees go into your associated token account for that mint. If the account does not exist, the first transaction creates it (rent about 0.00204 SOL, reclaimable when you close the account later).
* The page ends with a link to the last transaction.

## How to read the results

* Withdraw does not mint new tokens or change total supply: fees were already deducted from senders on each transfer; withdraw only moves withheld balances into your account.
* Actual amounts may differ from “volume × fee rate”: the rate is set by basis points and a per-transfer cap, and withheld balances accumulate across many transfers, including before and after rate changes.
* “No fees to withdraw” usually means no transfers have happened since the fee was enabled, or you already withdrew. Transfers into pool or program accounts are taxed the same way and count toward withheld balances.
* You cannot withdraw fees to another wallet in one step: the authority wallet signs, so funds go only to its own token account. To send them elsewhere, transfer withdraw authority first.

## Connect with GTokenTool <a href="#connect-gtokentool" id="connect-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow the latest updates](https://x.com/gtokentool)
* **Official docs**: [Browse the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

<figure><img src="../../.gitbook/assets/vi-CtkYqXvUMELN6FS2xcMF-image.png" alt=""><figcaption><p>输入token-2022代币</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-pheDzVoKILiXuNNUXUg2-image.png" alt=""><figcaption><p>提取权限地址和当前钱包地址一致</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-cRr1L5r5IhN2Q82csMTK-image.png" alt=""><figcaption><p>点击扫描并提取</p></figcaption></figure>

## Kết nối GTokenTool

* **Telegram**: [Tham gia nhóm](https://t.me/gtokentool)
* **Twitter (X)**: [Theo dõi](https://x.com/gtokentool)
* **Tài liệu**: [docs.gtokentool.com](https://docs.gtokentool.com/)
* **YouTube**: [Kênh GTokenTool](https://www.youtube.com/@GTokenTool)

> **Tuyên bố rủi ro**
>
> Thông tin chỉ mang tính tham khảo. GTokenTool không khuyến nghị hay bảo đảm bất kỳ tài sản nào. Giá biến động mạnh — hãy đầu tư thận trọng.
