---
description: Burn a set number of tokens from the connected wallet to reduce the total supply. A burn can't be undone.
---

# How to burn Solana tokens

**[Open the tool](https://sol.gtokentool.com/en/Token/management/actions/burn-token)** <!-- tool-cta -->

GTokenTool's burn tool destroys tokens in your wallet: the tokens are permanently removed and the total supply drops by that amount. There's no contract to write; pick the token, enter an amount and confirm in your wallet.

Projects use it to run a deflation plan or a burn event and show the community a long-term commitment. Note that a burn on its own doesn't guarantee a higher price.

## Before you start

1. A Solana wallet such as Phantom ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. Enough SOL in the wallet. The burn fee is 0.01 SOL; the on-chain network fee is paid separately by the connected wallet.
3. The contract address of the token to burn, plus the amount you plan to burn. The tokens need to sit in the connected wallet.

## Steps

### 1. Connect your wallet

Open the [GTokenTool](https://www.gtokentool.com) token burn page: [https://sol.gtokentool.com/en/Token/management/actions/burn-token](https://sol.gtokentool.com/en/Token/management/actions/burn-token)

Click connect in the top right, choose Phantom and select **Main** (mainnet) as the network node. The screenshot below uses testnet; select Main for real use.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Connected wallet with Solana Mainnet selected</p></figcaption></figure>

### 2. Enter the token to burn

Fill the token address field with the address of the token you want to burn. Once it loads, the page shows the token's details; confirm it's the one you mean to work with.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Enter the token and load its details</p></figcaption></figure>

### 3. Set the burn amount

Type the amount into **Burn amount**, or click 25%, 50%, 75% or All to fill it in by percentage. The line below the field shows the connected wallet's burnable balance so you can check the number.

{% hint style="warning" %}
A burn can't be undone. Burned tokens leave circulation permanently and can't be recovered.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Enter or pick the burn amount</p></figcaption></figure>

### 4. Submit the burn

Check the amount once more, click `Confirm burn` and confirm the transaction in the wallet window. When it goes through, the page reports the burn succeeded.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Confirm in your wallet</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Burn confirmed</p></figcaption></figure>

## Results and notes

* Once the page reports success, both the token balance in your wallet and the token's total supply drop accordingly.
* Before burning, make sure you fully understand why you're burning and how it affects the project's token economics.
* A burn is irreversible. Once executed, the burned tokens are gone from circulation for good. Check the amount carefully before you submit; a wrong number can cost you real money.

## FAQ

### Q: What does closing an account mean?

**A:** Every time you receive a new token, Solana automatically opens a token account for it under your address. Closing the account means destroying all the tokens in it and shutting the account. It has no effect on your wallet itself, so don't worry.

### Q: Can NFTs be burned?

**A:** Here it means LP tokens from adding liquidity. Adding liquidity on Orca gives you an NFT, and burning it isn't supported for now; what you can burn today is Raydium and Meteora LP.

### Q: Can I withdraw liquidity after burning the LP?

**A:** No. Once the LP is burned, the liquidity can never be withdrawn.

### Q: Can a burn be reversed?

**A:** No. Burned tokens are permanently removed and can't be recovered.

### Q: Does burning push the price up?

**A:** A burn alone doesn't guarantee a higher price, but a smaller supply can create a scarcity effect.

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
