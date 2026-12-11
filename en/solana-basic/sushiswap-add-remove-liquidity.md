---
description: "Add or remove liquidity on SushiSwap: pick the pair and fee tier, approve, and pull your liquidity."
---

# How to add / remove liquidity on SushiSwap

SushiSwap is an automated market maker (AMM) DEX, and it puts adding and removing liquidity behind the same pools entry. This guide follows the full flow for a V2-style position.

## Before you start

1. An EVM wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)).
2. The native coin for gas, plus both tokens you want to pool.
3. The right network and pair. SushiSwap runs on several chains, and the wrong network won't find your pool.
4. The token contract address and a base asset, so you don't pick a fake token that uses the same name.

## Steps

### 1. Open pools and connect your wallet

Go to [https://www.sushi.com/pools](https://www.sushi.com/pools), click `Create Position`, and connect your wallet.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>Opening SushiSwap pools</p></figcaption></figure>

### 2. Choose the network and pair

Check that the network in the top right is correct, then select the two tokens you want to pool.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Choosing the network and pair</p></figcaption></figure>

### 3. Choose the fee tier and price range

Pick a fee tier that matches the asset type and set the price range.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Choosing the fee tier and price range</p></figcaption></figure>

### 4. Enter the liquidity amounts and approve

Fill in both amounts and complete the approvals as the page prompts.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Entering the amount and approving USDC</p></figcaption></figure>

### 5. Preview and confirm

Click `Preview` to see the breakdown.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Clicking Preview</p></figcaption></figure>

Once it looks right, click `Add Liquidity` and confirm in your wallet. The LP tokens land in your wallet when it goes through.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Adding liquidity</p></figcaption></figure>

### 6. Remove liquidity

Click `Pools` → `My Positions`, find your position, and open it.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>My positions</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Position details</p></figcaption></figure>

Click `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Opening Remove liquidity</p></figcaption></figure>

Enter the amount to withdraw, click `Remove`, and confirm in your wallet.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Removing the full position</p></figcaption></figure>

## Results and notes

* You get LP tokens for the pool, and they earn you a share of that pair's trading fees.
* Removing liquidity only pulls your own share; other people's liquidity stays put.
* The first add or removal usually needs an approval; after that you generally don't approve again.
* For tokens with transfer taxes, dividends, or callbacks, add liquidity the V2 way, not as a V3 range position.
* Every step costs gas. Check the network and contract address before you submit.

## FAQ

### Q: Which chains does SushiSwap support?

**A:** SushiSwap is deployed on several EVM chains. Before you add liquidity, make sure the network in the top right matches the chain your token lives on.

### Q: Do I get back the same amounts I deposited?

**A:** No. You get both tokens back at the current ratio, so the amounts shift with price and fee income. Impermanent loss is possible.

### Q: Can I withdraw at any time?

**A:** Yes. There is no platform fee to remove liquidity, only gas.

### Q: Why can't I find my position?

**A:** Check the wallet address, the network, and that you're on the pools page. A different network or a different wallet won't show the position.

## Connect with GTokenTool

* **Telegram community:** [Join the official group](https://t.me/gtokentool)
* **Twitter (X):** [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs:** [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code:** [Visit the GitHub repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials:** [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool may change, update, or withdraw this notice at any time at its sole discretion and for any reason, without prior notice.
>
> The information above is for reference only. GTokenTool does not recommend or guarantee any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries substantial risk. **Invest with caution.**
