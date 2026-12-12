---
description: Full steps for adding liquidity to a TON token on STON.fi and minting LP tokens.
---

# Generate LP tokens on STON.fi

**[Open the tool](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

STON.fi is one of the main AMM decentralized exchanges on TON, and it supports creating pools, adding liquidity and removing liquidity with TON and any Jetton. Adding liquidity gives you LP tokens that represent your share of the pool, and the fees the pool earns show up in the LP token's value.

This guide follows the flow in order: connect a wallet, choose the token, enter the amounts, confirm. That is everything needed to add liquidity and mint LP tokens on STON.fi.

## Before you start

1. A TON wallet: Tonkeeper ([installation guide](install-the-tonkeeper-wallet.md)), OpenMask or MyTonWallet.
2. Mainnet TON for gas; at least 5–10 TON is advisable.
3. The pair you plan to provide liquidity for, with both sides roughly equal in value.
4. The token contract address and amount. Creating a pool plus gas usually costs about 1.7 TON extra, so the wallet needs at least 2.7 TON to send the transaction.
5. Safety: download wallets from official sources, test with a small amount before moving serious funds, and keep the mnemonic offline.

## Steps

### 1. Connect a wallet

Open the STON.fi website: [https://app.ston.fi/pools](https://app.ston.fi/pools), then click `Connect Wallet` in the top right.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption><p>The STON.fi Pools page with the Connect wallet button in the top right</p></figcaption></figure>

A list of wallets appears. Choose Tonkeeper, then approve the connection in the wallet extension popup.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption><p>The Connect wallet dialog with Ton Connect and WalletConnect under TON</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption><p>The Keeper screen: scan the QR code, or choose Browser Extension or Desktop</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. Generate liquidity

Click `Add liquidity` on the page and choose the token you want to pair.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption><p>The STON.fi Pools page with Provide liquidity and earn fees and the Add liquidity button</p></figcaption></figure>

Enter the token contract address, then set how many of the token you are adding.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption><p>Provide liquidity with the USD₮ / tsTON pair selected and the Enter tokens amount fields below</p></figcaption></figure>

### 3. Confirm the transaction

When everything looks right, click `Confirm`; the wallet popup appears, and you confirm there.

## Results and notes

* After you confirm in the wallet, the LP token showing on the pool page means the liquidity was added.
* Creating a pool plus gas usually costs about 1.7 TON extra, so the wallet needs at least 2.7 TON to send the transaction.
* The LP token's value moves with the pool's asset ratio, which is normal for an AMM pool and includes impermanent loss. Trading fees show up as the LP token gaining value; STON.fi doesn't list them separately.
* If you'd rather not do this on STON.fi directly, the GTokenTool TON site has liquidity tools too, with a 2 TON platform service fee per operation and on-chain gas on top: [Create liquidity](https://ton.gtokentool.com/fluidity/create) · [Add liquidity](https://ton.gtokentool.com/fluidity/add) · [Remove liquidity](https://ton.gtokentool.com/fluidity/remove) · [Burn liquidity](https://ton.gtokentool.com/fluidity/burn)

## FAQ

### Q: Why doesn't my token have an icon on STON?

**A:** You need to complete STON's application and have more than 10,000 U of liquidity in the pool before the token gets into STON's default list and receives an icon. Application link: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### Q: The page says my balance is too low when creating liquidity?

**A:** Creating a pool on STON costs about 1.7 TON extra once gas is included, so the wallet needs at least 2.7 TON to send the transaction.

### Q: Are there fees for trading on STON?

**A:** Each trade costs 0.3%: 0.2% grows the pool and goes to liquidity providers, and 0.1% goes to the STON.fi protocol.

### Q: Why does my LP token value keep changing?

**A:** That is normal for an AMM pool. The value moves with the pool's asset ratio, impermanent loss included.

### Q: Why don't I see any yield after adding liquidity?

**A:** The yield shows up as the LP token itself gaining value. STON.fi doesn't list fee income separately.

### Q: What is the minimum liquidity I can add?

**A:** In theory there is no minimum, but gas makes small amounts uneconomical. At least 10 TON of value is a sensible floor.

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
