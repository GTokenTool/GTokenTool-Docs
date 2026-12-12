# Create a token on TRON

**[Open the tool](https://tron.gtokentool.com/createToken)** <!-- tool-cta -->

GTokenTool's TRON token tool issues standard TRC-20 or tax TRC-20 tokens on TRON: fill in the name, symbol, decimals, total supply, and admin address, then sign the deployment with your wallet. No code needed.

The platform fee is a flat **500 TRX**. The energy the deployment needs is rented at market price the moment you click create, so there is nothing to stake up front: a standard token needs about **720,000** energy and a tax token about **950,000**, and the page shows the estimated total at the live rate.

## Video tutorial

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Before you start

1. TronLink, or any browser wallet that injects a TRON provider.
2. Enough TRX in the wallet: the 500 TRX platform fee, plus energy rental, plus a little bandwidth. The quote on the page is what counts.
3. A token name, symbol, decimals, and total supply in mind. Decimals take any integer from 0 to 18; the default is 6.
4. Network set to Mainnet. You can switch to testnet to try the flow first, but tokens issued on testnet have no value and live on a separate chain from mainnet.

## Steps

### 1. Open the create page and connect your wallet

Open [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken).

Check that the network in the top right says Mainnet, then click **Connect wallet**, pick TronLink in the wallet popup, and approve. The **Energy** panel at the top of the page shows the energy and bandwidth of the connected address. You don't need to stake for energy in advance: when you click **Start creating**, the shortfall is rented at market price automatically.

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Connect wallet"><figcaption><p>Mainnet, and the connected wallet in the top right</p></figcaption></figure>

### 2. Choose the token type

The page offers two TRC-20 contracts:

* **Standard token**: a plain TRC-20, no tax on transfers. Deploying takes about 720,000 energy.
* **Tax token**: every transfer deducts a market fee and a burn fee. You set both rates (0-100 each) at deployment and cannot change them afterwards; the burned share goes to `0xdead`. Deploying takes about 950,000 energy.

If all you want is a plain token, pick the standard token.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Choose the token type"><figcaption><p>Choose Standard token or Fee-on-transfer token</p></figcaption></figure>

### 3. Enter the token details

* **Token name**: the full name, for example `GToken`.
* **Token symbol**: the ticker wallets and price sites show, for example `GT`.
* **Decimals**: an integer from 0 to 18, default 6.
* **Total supply**: minted in full to the admin address at deployment. The contract has no mint function, so the supply never changes afterwards.
* **Admin address**: the wallet that will hold the tokens, usually the wallet you have connected. It becomes the contract owner, and the owner has only two powers, transferOwnership and renounceOwnership. There is no pause, no blocklist, and no way to change the tax rate.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Enter the token details"><figcaption><p>Token name, symbol, decimals, total supply and owner address</p></figcaption></figure>

### 4. Check the cost and create

The bottom of the form shows the cost of this deployment as you go:

* **Deployment fee**: a flat 500 TRX, collected by the platform contract.
* **Energy rental**: the energy the deployment needs is rented automatically at the live market rate. It starts at about 63 TRX for a standard token and runs higher for a tax token; the page quote is what counts.
* **Bandwidth**: keep a little extra TRX aside for bandwidth burn.

Make sure the **Estimated total** fits your wallet balance, click **Start creating**, then check the transaction in the TronLink popup and confirm. Once the transaction confirms, the page gives you the contract address of the new token and the contract source used for this deployment.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Check the cost and create"><figcaption><p>Wallet balance, deployment fee, energy rental and the total needed, then Create token</p></figcaption></figure>

### 5. Verify the source (optional)

The page provides the Solidity source used at deployment (Solidity v0.8.6, optimizer on, 200 runs, MIT license). Submit it to TronScan verification to mark the contract as open-source; the steps are in the Token open-source verification tutorial.

{% hint style="info" %}
Energy rental moves with the market. Before you submit, go by the Estimated total shown on the page.
{% endhint %}

## Results and notes

* The page gives the contract address and [TronScan](https://tronscan.org) shows it, which means the deployment succeeded.
* Total supply is minted once at deployment. You cannot mint more afterwards.
* The market and burn rates of a tax token are fixed at deployment and cannot be changed; the burned share goes to `0xdead`.
* The owner has only two powers, transfer ownership and renounce ownership. There is no pause, blocklist, or fee-change entry point.
* Testnet and mainnet are separate chains. Tokens issued on testnet never show up on mainnet.

## FAQ

### Q: Do I need to stake energy before creating a token?

**A:** No. When you click **Start creating**, the missing energy is rented at market price. Just keep enough TRX in the wallet to cover the platform fee, the rental, and bandwidth.

### Q: How much TRX do I need in total?

**A:** A flat 500 TRX platform fee, plus energy rental, plus a little bandwidth. The page shows the estimated total, and there is no fixed TRX threshold.

### Q: Can I mint more after deployment?

**A:** No. Both the standard and tax contracts mint the whole supply in the constructor, and neither has a mint function.

### Q: Should I pick the standard token or the tax token?

**A:** Pick the standard token if you don't need a transfer tax. Pick the tax token if you want a market fee and a burn fee on every transfer; both rates are set at deployment and cannot be changed afterwards.

### Q: How do I make the contract open-source on TronScan?

**A:** Submit the Solidity source the page provides (v0.8.6, optimizer 200 runs, MIT license) to TronScan verification. Once it passes, the contract is shown as verified.

## Connect with GTokenTool

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
