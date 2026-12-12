# Create a Solana presale

**[Open the tool](https://sol.gtokentool.com/en/presale)** <!-- tool-cta -->

## Key points

* **What it does**: a fair launch / presale configuration tool for tokens on Solana. You set the sale rules and the platform handles distribution.
* **How the parameters work**:
  * **Price**: set a price per lot (in SOL) and the token amount per lot.
  * **Supply**: set the total number of lots. The wallet balance must be at least total lots × tokens per lot.
  * **Purchase limit**: cap how many lots one address can buy, so a single whale can't take the whole sale.
  * **Mode**: controlled by a toggle. **On** = spot mode (buyers receive tokens as soon as they pay); **Off** = presale mode (tokens are handed out manually or later).
* **Before you start**: you need the token address, enough tokens in the wallet to distribute, and SOL to pay gas.

## Video tutorial

{% embed url="https://youtu.be/yozU3RQlW3I" %}

## Creating the presale

### 1. Connect your wallet

Open the SOL presale page: [https://sol.gtokentool.com/en/presale](https://sol.gtokentool.com/en/presale)

On the rune creation page, click **Connect** in the top right corner and select the Main network. The screenshots here use testnet.

<figure><img src="../../.gitbook/assets/en-solliq-presale-connect.png" alt=""><figcaption><p>Connect a wallet on Solana to continue: Solong or Phantom</p></figcaption></figure>

### 2. Fill in the parameters

<figure><img src="../../.gitbook/assets/en-solliq-presale-parameters.png" alt=""><figcaption><p>Presale name, token address, price per share, tokens per share, total shares and buy limit</p></figcaption></figure>

**Name:** the name of the theme you want to create.

**Token address:** the address of the token you're selling in the presale. Token-2022 fee tokens aren't supported.

**Price per lot (SOL):** the price of each lot. Multiple purchases are supported.

**Tokens per lot:** how many tokens each lot gives the buyer.

**Total lots:** the total number of lots on sale. Make sure the account holds enough tokens (total lots \* tokens per lot), or creation fails and you bear the loss.

**Purchase limit per address:** the maximum number of lots a single address can buy.

**Instant token delivery:** switch it on for a rune; leave it off for a presale.

### 3. Click "Confirm" to create the presale

<figure><img src="../../.gitbook/assets/en-solliq-presale-deploy.png" alt="Deploy card with the Confirm button and the 2% fee"><figcaption><p>Deploy: double-check the numbers, then confirm in your wallet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-14-53.png" alt=""><figcaption><p>Second wallet confirmation</p></figcaption></figure>

When creation succeeds, a "Created successfully" message appears. You can then follow the presale under **Manage runes**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-15-08.png" alt=""><figcaption><p>Success message</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-16-41.png" alt=""><figcaption><p>Rune list</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-17-20.png" alt=""><figcaption><p>Viewing a rune</p></figcaption></figure>

## FAQ

### Q: Where can I see the runes I've created?

**A:** On the [Manage runes](https://sol.gtokentool.com/en/presale/managementPresale) page. Make sure you're connected with the right wallet.

### Q: Can I change the name or supply after creating a rune?

**A:** No. Once it's on-chain, it can't be changed.

### Q: What does it cost to create a rune?

**A:** Creation costs around 0.5 SOL in Solana transaction fees. Each lot sold takes 2% of the proceeds.

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
