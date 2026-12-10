---
---

# Create a token on svmBNB

## What is svmBNB Chain?

svmBNB Chain uses SVM as its execution layer and BNB Chain as its settlement layer. By building on BNB Chain, a leading global blockchain with a rich ecosystem, deep TVL (around 6 billion USD), and a large user base, svmBNB Chain brings SVM's high-performance features to a much wider audience.

## How to use the svmBNB token creation tool <a href="#id-2cf5" id="id-2cf5"></a>

1. Connect your TokenPocket wallet
2. Enter the token name and symbol
3. Upload the token logo (a square of more than 200 pixels is recommended)
4. Set the decimals and the total supply
5. Write a description for the token
6. Set the metadata update, freeze, and mint authorities
7. Create the token, sign the transaction, and wait for it to finish

## Before you start

1. The TokenPocket extension installed. Setup guide: [svmBNB wallet setup](svmbnb-shi-pei-qian-bao-an-zhuang-yu-shi-yong.md)
2. At least 0.1 svmBNB in the wallet
3. A VPN or accelerator ready, so the connection stays stable
4. The logo and the token details

## Steps

### 1. Open the GTokenTool website

{% embed url="https://sol.gtokentool.com/zh-cn/Token/createToken" %}

### 2. Select the right network and connect a funded wallet with TokenPocket

<figure><img src="../.gitbook/assets/image (427).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (428).png" alt=""><figcaption></figcaption></figure>

When it connects, the page looks like the screenshot below and the button shows the connected address.

<figure><img src="../.gitbook/assets/image (417).png" alt=""><figcaption></figcaption></figure>

Make sure the network your wallet is on is also svmBNB.

<figure><img src="../.gitbook/assets/image (418).png" alt=""><figcaption></figcaption></figure>

### 2. Enter the token details and upload the logo

With the wallet connected, pick the token mode first, then fill in the details:

**Token name:** the name of the token (for example GTokenTool). English, Chinese, or a mix of both is accepted, up to 32 characters.

**Token symbol:** the short ticker (for example GT). English, Chinese, or a mix of both is accepted, up to 10 characters.

**Decimals:** decimals define how small a unit the token can be split into. SPL tokens go up to 9 decimals; 6 is common for utility tokens and 9 for high-precision apps, and 0 is usually for NFTs. The values below are a good reference:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption></figcaption></figure>

**Total supply:** with 9 decimals the supply cannot exceed 10 billion; with 8 decimals it cannot exceed 100 billion, and so on.

**Logo:** the token avatar for svmBNB. It is what shows in wallets alongside the token (images up to 2M).

### 3. Add the optional details

If you want to add contact links, click the optional details button to expand that section.

<figure><img src="../.gitbook/assets/Snipaste_2025-03-08_18-52-19 (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-03-08_18-52-51 (1).png" alt=""><figcaption></figcaption></figure>

**Website:** the link to your website.

**Telegram:** the link to your Telegram.

**Twitter:** the link to your Twitter.

**Discord:** the link to your Discord.

**Description:** a short description of your token.

**Tags:** up to 5 tags. Type one and click **Add**; remove any tag you no longer want.

### 4. Set a vanity address (optional)

If you want a custom contract, create a token with a vanity address.

<figure><img src="../.gitbook/assets/Snipaste_2025-03-08_19-05-37.png" alt=""><figcaption></figcaption></figure>

### 5. Set the authorities (optional)

Metadata update, freeze, and mint authorities.

* **Metadata update authority:** revoking it means you can no longer change the token metadata.
* **Freeze authority:** revoking it means you can no longer freeze tokens in holder wallets.
* **Mint authority:** revoking it makes investors feel safer and is often part of a token succeeding. Once revoked, you can no longer mint more supply.

<figure><img src="../.gitbook/assets/Snipaste_2025-03-08_19-08-20.png" alt=""><figcaption></figcaption></figure>

### 6. Click Confirm to create

Wait for the images to upload, then confirm in the wallet popup.

<figure><img src="../.gitbook/assets/image (429).png" alt=""><figcaption></figcaption></figure>

When it finishes you can see the token address. Click to copy it.

<figure><img src="../.gitbook/assets/image (431).png" alt=""><figcaption></figcaption></figure>

## FAQ

### Q: How is creating a token on SVMBNB different from a standard BSC token?

**A:** SVMBNB runs on Solana virtual machine technology, so the development language and contract structure can differ from a standard BSC token and you need to work within the SVM environment.

### Q: What does it cost to create a token?

**A:** Mainly gas and any audit you choose, depending on how congested the network is and how complex the contract is.

### Q: How do I keep the token safe?

**A:** Get a professional audit, start from an audited codebase, and use authority controls with an emergency stop.

### Q: How do I add liquidity after creating the token?

**A:** Create a trading pair on a DEX that supports it and seed it with initial liquidity. Watch out for rug pull risk.

### Q: Why did my token trade fail?

**A:** Common causes: no liquidity added, slippage set too low, restrictions in the token logic, or a flaw in the contract.

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the Gitbook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
