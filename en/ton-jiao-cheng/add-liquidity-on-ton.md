---
description: Add liquidity to an existing STON.fi pool, with the other side matched automatically to the pool's ratio.
---

# Add liquidity on TON

**[Open the tool](https://ton.gtokentool.com/fluidity/add)** <!-- tool-cta -->

The add liquidity tool tops up a pool that **already exists** on STON.fi: choose the pair, enter an amount on either side, and the page matches the other side to the pool's current ratio before you confirm and collect LP. It is meant for adding to a pool after it has been created.

The platform service fee is **2 TON per wallet operation**, with on-chain gas on top. You can connect a wallet, or import a private key or mnemonic and sign locally.

## Before you start

1. A Tonkeeper wallet ([Install the Tonkeeper wallet](install-the-tonkeeper-wallet.md)), or a private key or mnemonic ready to import.
2. The target pool already exists, and you know which pair you are adding to (TON / USD₮, for example).
3. TON and the matching Jetton in the wallet, with both sides sized to the pool's ratio.
4. The platform service fee is 2 TON per wallet operation, with on-chain gas on top.

## Steps

### 1. Open the add liquidity page

Open the page: [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/en-ton3-liq-add-open.png" alt="Add liquidity"><figcaption><p>The Add liquidity page with the pair, the amount cards and the transaction preview</p></figcaption></figure>

### 2. Choose the pair

Under **Select pair**, confirm the base token and the quote token, then pick the matching STON.fi pool.

<figure><img src="../.gitbook/assets/en-ton3-liq-add-pair.png" alt="Choose the pair"><figcaption><p>Choose the pair: BASE TOKEN TON against QUOTE TOKEN USD₮, with the STON.fi pool row underneath</p></figcaption></figure>

### 3. Set the deposit amounts

Enter the amount for one side under **Set deposit amounts**:

* **Auto-calculate**: enter one side and the other is matched to the pool's current ratio.
* **Manual entry**: fill in both sides yourself; the page warns you when the ratio drifts far from the pool.

After the deposit you receive LP tokens for your share.

<figure><img src="../.gitbook/assets/en-ton3-liq-add-amount.png" alt="Set the deposit amounts"><figcaption><p>Set the amount: 100 USD₮ typed on the USD₮ side, with the TON side calculated at the pool ratio</p></figcaption></figure>

### 4. Check the trade preview

**Trade preview** on the right shows the amounts for both sides, the expected LP, your LP share after the deposit, slippage, the service fee and the network gas.

<figure><img src="../.gitbook/assets/en-ton3-liq-add-preview.png" alt="Trade preview"><figcaption><p>Transaction preview: both deposit amounts, Estimated LP, pool share after deposit, slippage and service fee</p></figcaption></figure>

### 5. Add the liquidity

Click **Add liquidity** and confirm the transaction in your wallet. Once it lands on-chain, the LP goes into your wallet and the pool's reserves on both sides go up.

<figure><img src="../.gitbook/assets/en-ton3-liq-add-submit.png" alt="Add liquidity button"><figcaption><p>Add liquidity becomes active once a wallet is imported; the service fee reads 2 TON</p></figcaption></figure>

## Results and notes

* After you confirm in your wallet, the page showing the transaction as successful along with the LP amount means the deposit went through; you can check it on STON.fi or in a TON explorer.
* Both sides follow the pool's current ratio; when you enter only one side, the page works out the other.
* The platform service fee is 2 TON per wallet operation, with on-chain gas on top, at whatever the page and your wallet confirmation screen show.
* After the deposit, the LP's value moves with the pool's asset ratio and includes impermanent loss; trading fees show up in that LP value.

## FAQ

### Q: Do both sides have to be worth the same?

**A:** The page matches the other side to the pool's current ratio, keeping both sides roughly equal in value. If you enter both manually and drift well away from the ratio, the page warns you.

### Q: What does adding liquidity cost?

**A:** A 2 TON platform service fee per wallet operation, with on-chain gas on top, at whatever your wallet confirmation screen shows.

### Q: How do I withdraw after adding?

**A:** Use [Remove liquidity on TON](remove-liquidity-on-ton.md), pick the LP position and the percentage to withdraw, and redeem both assets.

### Q: Where does the yield come from?

**A:** From the pool's trading fees, which show up as the LP tokens gaining value. The page doesn't show daily yield separately.

### Q: Can I add liquidity from several wallets?

**A:** Yes. The page supports both wallet and private key operations; with several wallets imported, each one signs separately and is billed separately.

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
