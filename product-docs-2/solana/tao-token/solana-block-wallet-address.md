---
description: Đóng băng tài khoản token Solana.
icon: lock
---

# Đóng băng tài khoản Solana

The freeze-account tool lets a project that still holds Freeze Authority lock a user’s token account. Once frozen, that account cannot receive or send the token — an on-chain blocklist. You can unfreeze it later. SPL and Token-2022 tokens are supported.

Typical uses: freeze stolen funds after a hack so they cannot be moved further; limit malicious users or bots. You can act on a single address, or filter holders and run a batch.

## Before you start

1. Freeze Authority was kept when the token was created, and the connected wallet is that freeze-authority address. If Freeze Authority was revoked, this tool will not work.
2. The target address to freeze (or unfreeze): either a holder wallet address or a token account address.
3. Enough SOL in the wallet for the service fee and network fees. The right-hand **Operation summary** shows the fee for this run (in screenshots, a single freeze is 0.05 SOL and a batch freeze is 0.0001 SOL per address — always trust the live page).

## Các bước

### 1. Open Freeze Account and connect your wallet

Open the freeze page: [https://sol.gtokentool.com/vi/Token/management/actions/freeze](https://sol.gtokentool.com/vi/Token/management/actions/freeze)

Connect your wallet and select **Main** (mainnet) as the network.

### 2. Choose single freeze / unfreeze

Near the top there are two modes: **Freeze / Unfreeze** for one address, and **Batch freeze / unfreeze** after filtering holders (see step 4).

For a single address, click **Freeze / Unfreeze**. It freezes or unfreezes one holder wallet or token account. A frozen account cannot receive or send that token.

### 3. Enter addresses and freeze or unfreeze

Enter the **Token address** first. After it loads, the Operation summary shows the freeze-authority address and whether the current wallet holds that authority (continue only when it shows that the current wallet has permission).

Then under **Operation address**:

1. **Address type**: choose **Holder wallet address** or **Token account address**.
2. **Address**: paste the address to act on.
3. **Action**: choose **Freeze** or **Unfreeze**.

When filled in, the summary shows the token symbol, the target balance, and freeze status. Confirm, click the button on the right, and approve the transaction in your wallet.

### 4. Batch freeze / unfreeze

To handle many addresses at once, click **Batch freeze / unfreeze**. It filters holder addresses first, then freezes or unfreezes the selected accounts together.

**① Enter the token address**: same as the single-address flow.

**② Choose address type and action**: address type can be **Holder wallet address** or **Token account address**; action is **Freeze** or **Unfreeze**.

**③ Set filters (optional)**: you can set **Holding value** (≥ how many SOL) and **Token balance** (≥ how many tokens). Holding value is converted to a token amount at the current price; if both are set, addresses that match either condition are kept.

**④ Whitelist (optional)**: one wallet address per line. Addresses on the whitelist will not be frozen.

**⑤ Build the freeze list**: click **Query holder wallet addresses**. Matching addresses are added to the **Blacklist**, and the count is shown. Review the list carefully, submit the batch, and approve the transaction in your wallet.

## Kết quảs and notes

* After the transaction confirms, check the target account on [Solscan](https://solscan.io) to verify freeze status.
* Freeze Authority must still be held by the connected wallet. If it was revoked, freeze and unfreeze will fail.
* Freezing only affects that token account for this mint; it does not lock the wallet’s SOL or other tokens.

## FAQ

### Q: What does blocklisting (freeze) do?

**A:** Freezing temporarily blocks an account from receiving or sending that token. The account cannot transfer or trade the token until it is unfrozen.

### Q: Who can freeze an account?

**A:** Only a wallet that holds Freeze Authority for that token can freeze accounts.

### Q: Can a frozen account still receive the token?

**A:** No. A frozen account cannot receive or send that token.

### Q: How do I unfreeze an account?

**A:** A wallet that still holds Freeze Authority can unfreeze at any time on this page by choosing **Unfreeze** as the action.

### Q: Does freezing hurt overall token liquidity?

**A:** It only affects the frozen accounts. The rest of the token’s circulation is unchanged.

## Connect with GTokenTool <a href="#connect-gtokentool" id="connect-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow the latest updates](https://x.com/gtokentool)
* **Official docs**: [Browse the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

<figure><img src="../../.gitbook/assets/vi-20ipbQz1IYOochBznIhR-image.png" alt=""><figcaption><p>连接钱包并选择网络</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-C8WesjnueUVsxwGmWE29-image.png" alt=""><figcaption><p>单个冻结</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-QFrgSjWDuzIxyDSaAG89-image.png" alt=""><figcaption><p>输入代币地址</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-ecrv6e7CJCmd9py0O7CE-image.png" alt=""><figcaption><p>选择地址类型、输入地址并选择执行动作</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-EcZnL4kHUvZwTxJBZRdA-image.png" alt=""><figcaption><p>批量冻结</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-eD7NTHFZlBhnT6iaLr63-image.png" alt=""><figcaption><p>输入代币地址</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-XgExOExIQpXPk8adjdbg-image.png" alt=""><figcaption><p>选择地址类型以及执行动作</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-Rg8GKlznrQHO7J88Xwlv-image.png" alt=""><figcaption><p>持仓价值、代币余额选填</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-fQJXNVC9xcL02nMGXUWh-image.png" alt=""><figcaption><p>白名单（排除项）</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-JRj91oIk85MFNPMKgUvq-image.png" alt=""><figcaption><p>查询持币钱包地址，生成冻结清单</p></figcaption></figure>

## Kết nối GTokenTool

* **Telegram**: [Tham gia nhóm](https://t.me/gtokentool)
* **Twitter (X)**: [Theo dõi](https://x.com/gtokentool)
* **Tài liệu**: [docs.gtokentool.com](https://docs.gtokentool.com/)
* **YouTube**: [Kênh GTokenTool](https://www.youtube.com/@GTokenTool)

> **Tuyên bố rủi ro**
>
> Thông tin chỉ mang tính tham khảo. GTokenTool không khuyến nghị hay bảo đảm bất kỳ tài sản nào. Giá biến động mạnh — hãy đầu tư thận trọng.
