---
description: Burn Sui tokens you hold right from the token management page.
---

# Burn a Sui token

**[Open the tool](https://sui.gtokentool.com/en/Token/management)** <!-- tool-cta -->

The Sui token management page has burning built in: open **Token management**, search for or select a token, then switch to the **Burn token** tab to destroy tokens in your wallet without leaving the page. Burning permanently cuts the total supply, and the whole process is on-chain.

The platform fee is **1 SUI per transaction**, and you pay network gas on top.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup guide](sui-wallet-setup-and-usage.md).
2. Keep at least **2 SUI** in the wallet: 1 SUI for the fee plus enough for network gas.
3. The tokens you want to burn have to be in the connected wallet.

## Steps

### 1. Open token management and connect a wallet

Token management: [https://sui.gtokentool.com/en/Token/management](https://sui.gtokentool.com/en/Token/management)

Check that the network in the top right is **Mainnet**, click **Connect wallet**, and use Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Connect wallet in the top right"><figcaption><p>Check Main in the top right, then click Connect</p></figcaption></figure>

### 2. Search for or select a token

Enter the token address under **Search token** and click **Search**, or just click the token you want to burn under **My tokens**.

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="Search for or select a token"><figcaption><p>Search for a token or pick one from My tokens</p></figcaption></figure>

### 3. Switch to Burn token and enter an amount

Click the **Burn token** tab at the top and enter how many tokens to destroy under **Amount**.

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="Token management actions"><figcaption><p>Burn Token tab in Token management</p></figcaption></figure>

### 4. Click Burn and confirm in your wallet

Check the amount, click **Burn**, and confirm the transaction in the wallet popup. The page shows a 1 SUI fee.

### 5. Check the result

When the transaction succeeds, the page shows a transaction hash. Click it to see the burn result on Suiscan.

## Results and notes

* A transaction hash on the page that you can also look up on Suiscan means the burn worked.
* Burning **permanently cuts the total supply and can't be undone**, so confirm the token and amount before you sign.
* You need the token's authority (TreasuryCap) to burn, and you can only burn what the connected wallet holds.
* The fee is **1 SUI per transaction**, plus network gas.

## FAQ

### Q: Where's the burn entry?

**A:** Open **Token management**, search for or select a token, and click the **Burn token** tab at the top.

### Q: Can a burn be undone?

**A:** No. Burning permanently reduces the supply, and there's no way back once the transaction confirms. Check the amount carefully.

### Q: Why does it say I don't have permission?

**A:** Burning needs the token's TreasuryCap (the mint and burn authority). If that authority was transferred to another address or revoked, you can't proceed.

## Connect with GTokenTool

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
