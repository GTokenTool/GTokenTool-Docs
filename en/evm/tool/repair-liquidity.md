---
description: Enter the total target reserves and the contract tops up only the gap, putting a V2 pool back where it belongs.
---

# Repair liquidity: bring a V2 pool to your target reserves

**[Open the tool](https://www.gtokentool.com/en/tool/liquidity?chainId=56)** <!-- tool-cta -->

Repair liquidity doesn't ask how much you want to add; it asks how much the pool should end up with. The contract reads the on-chain reserves once, adds only the gap between target and current, and mints the extra LP to the current wallet. A target below the current reserves reverts.

## Before you start

1. Open the repair liquidity tool: [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56) and switch the top bar to the network the pool is on.
2. Have the token address ready and know the pool's factory and the currency on the other side. `V2 factory` offers PancakeSwap V2 / FistSwap, and `Currency` offers BNB (native coin), USDT, USD1, BUSD, U, DOGE and FIST.
3. Hold **both sides of the pair** (the gap amount) plus gas in your wallet. The native side is paid through `msg.value`; the token side is approved automatically before the transaction, for exactly this gap.

## Steps

### 1. Choose the factory and currency, enter the token address and target reserves

Pick the `V2 factory` and the `Currency (other side of the pool)` first, then enter the pool's other token address under **Token address (ERC-20)**. The page fills in the token name, ticker and decimals below the box, so a mistyped address stands out immediately.

Both `Target reserves` fields take the pool's **final total**, not the amount you're adding this time; the **Current …** figure under each box is what's on-chain right now. When you're done, click `Read pool and calculate the gap`: you have to click it again for the **Calculation breakdown** below to refresh against the new target.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Choose the factory and currency, then enter the total target reserves</p></figcaption></figure>

### 2. Check the calculation breakdown

The **Calculation breakdown** pins the gap down: pair address, current reserves, target reserves, top-up needed, estimated LP received, and price (it stays put when your target ratio matches the current one). The on-chain figure comes from `calculateTokenAmount`, and the page also computes it locally to compare; if the two disagree, the page tells you to check before continuing.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Current reserves, target reserves and the top-up needed at a glance</p></figcaption></figure>

### 3. Run the repair

The **Run** card lists the balance on each side first, and a side that's short is called out before you click. Click `Repair liquidity` and the steps run in order: step 1 approves the token to the repair contract, step 2 approves the currency when the other side is a token too, and then the repair transaction is submitted. The native side is paid through `msg.value` and needs no approval.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>A short balance is flagged before you can run the repair</p></figcaption></figure>

## Results and notes

* On success the page shows **Repair succeeded** with the transaction hash and re-reads the pool; **Current reserves** should now equal your targets.
* `Estimated LP received` is an estimate. Fees taken on the way affect the real number, so go by the receipt and your LP balance.
* The target must be above the current reserves or the contract reverts. If you only want to inspect the pool, read it without entering targets and no gap is calculated.
* Enter both sides at the same price ratio; a skewed ratio means you're moving the price yourself.
* On a chain without the repair contract the page says the repair liquidity contract isn't deployed there. Switch to a supported chain and try again.

## FAQ

### Q: Is the target reserve the amount I'm adding?

**A:** No. It's the pool total after the repair; the page works out target minus current for you.

### Q: Does repairing change the pool price?

**A:** Topping up both sides in the same ratio leaves the price essentially unchanged. If your target ratio doesn't match the market price, you're moving it on purpose.

### Q: Do I need to remove liquidity and add it back?

**A:** No. The contract adds only the gap and mints the matching LP straight to you, which skips the remove-and-re-add routine.

### Q: Why is the button grayed out?

**A:** It stays disabled when the pool hasn't been read, no gap was calculated, or the target is below the current reserves. Fix the targets and click `Read pool and calculate the gap` again.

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
