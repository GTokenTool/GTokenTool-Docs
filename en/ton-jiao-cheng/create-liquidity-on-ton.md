---
description: Create a liquidity pool for a TON token on STON.fi and set its starting price.
---

# Create liquidity on TON

**[Open the tool](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

The create liquidity tool opens a TON/Jetton pair on STON.fi: pick the token, enter amounts for both sides, and the ratio of that first deposit sets the starting price. Confirm, sign in your wallet, and the pool is live with your LP. It is meant for the first market open after a token launches.

The platform service fee is **2 TON per wallet operation**, with on-chain gas on top. You can connect a wallet, or import a private key or mnemonic and sign locally.

## Before you start

1. A Tonkeeper wallet ([Install the Tonkeeper wallet](install-the-tonkeeper-wallet.md)), or a private key or mnemonic ready to import.
2. Enough TON and the Jetton you are pairing in the wallet, with both sides sized for the opening price you have in mind.
3. The master contract address of the target Jetton.
4. The platform service fee is 2 TON per wallet operation, with on-chain gas on top; importing several wallets bills per wallet.

## Steps

### 1. Open the create liquidity page

Open the page: [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/en-ton2-liq-create-open.png" alt="Create liquidity"><figcaption><p>The Create a pool page with the wallet, DEX and Liquidity parameters sections</p></figcaption></figure>

### 2. Prepare the wallet

* **Wallet connected**: the wallet in the top right is used as it is; no private key needed.
* **Private key or mnemonic**: import it in the wallet area; the key is only used for local signing and is never uploaded.

Once imported, the page shows the wallet address and its TON balance.

<figure><img src="../.gitbook/assets/en-ton2-liq-create-wallet.png" alt="Prepare the wallet"><figcaption><p>Private key entered, with the Wallet address and TON balance filled in next to it</p></figcaption></figure>

### 3. Choose the DEX

Check **STON.fi** under **DEX selection**. STON.fi is the only DEX supported right now; others are being added.

<figure><img src="../.gitbook/assets/en-ton2-liq-create-dex.png" alt="Choose the DEX"><figcaption><p>STON.fi selected under DEX, next to More DEXes coming soon</p></figcaption></figure>

### 4. Set Token A and Token B

* **Token A**: TON by default; enter how much TON goes into the pool.
* **Token B**: search for the Jetton or paste its master contract address, then enter how many tokens go into the pool.
* The page works out the **estimated starting price** and **estimated LP** from the two amounts.

The ratio of that first deposit is the pool's starting price. Put in 100 TON and 10,000 tokens, for example, and the starting price is 1 TON = 100 tokens.

<figure><img src="../.gitbook/assets/en-ton2-liq-create-tokens.png" alt="Set Token A and Token B"><figcaption><p>Token B picked and both sides filled in, 10 TON against 1000 USD₮, with the Estimated starting price below them</p></figcaption></figure>

### 5. Check slippage and fees

* **Slippage (%)**: 1% by default; the estimated LP is reduced by this percentage, which becomes the minimum LP you receive.
* **Service fee**: 2 TON per wallet operation, plus on-chain gas.
* Make sure the wallet holds enough TON and Jettons.

<figure><img src="../.gitbook/assets/en-ton3-liq-create-slippage.png" alt="Slippage and fees"><figcaption><p>SLIPPAGE (%) at 1%, the note on the minimum LP out, and the pool and wallet notices below</p></figcaption></figure>

### 6. Create the liquidity

Click **Create liquidity** and confirm the transaction in your wallet. Once it lands on-chain, the pool shows up on STON.fi and the LP goes into your wallet.

<figure><img src="../.gitbook/assets/en-ton3-liq-create-submit.png" alt="Create liquidity button"><figcaption><p>The service fee line for 2 TON and the Create a pool button under it</p></figcaption></figure>

## Results and notes

* After you confirm in your wallet, the page showing the pool details and LP amount means the pool was created; you can check it on STON.fi or in a TON explorer.
* The starting price comes from the ratio of that first deposit. Afterwards, adding or removing liquidity and trading move the pool's ratio, but you cannot set the price directly.
* The platform service fee is 2 TON per wallet operation, with on-chain gas on top. Importing several wallets bills per wallet.
* Check the token contract address and amounts before creating. The assets you deposit are locked as your share of the pool, and you get them back by removing liquidity.

## FAQ

### Q: How is the starting price set?

**A:** By the ratio of the two amounts in the first deposit. Put in 100 TON and 10,000 tokens, and the starting price is 1 TON = 100 tokens.

### Q: What does creating a pool cost?

**A:** A 2 TON platform service fee per wallet operation, with on-chain gas on top, at whatever your wallet confirmation screen shows.

### Q: How is this different from creating a pool directly on STON.fi?

**A:** Here you choose the token, enter amounts, and get the starting price and LP worked out on one page, and you can import wallets to run several at once. The platform charges a 2 TON per wallet operation fee for it. Creating the pool directly on STON.fi avoids that fee, but takes more steps.

### Q: Can I change the starting price after creating the pool?

**A:** Not directly. The price follows the pool's current asset ratio, so only adding or removing liquidity and trading move it.

### Q: Are other DEXs supported?

**A:** Only STON.fi for now; others are being added.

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
