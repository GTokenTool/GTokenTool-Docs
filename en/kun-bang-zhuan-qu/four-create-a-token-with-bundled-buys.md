---
description: Create a Four.meme token and make the first buys from several wallets in the same block. Upload a logo, set a custom tax, and give each wallet its own buy amount.
---

# Create a Four.meme token with bundled buys

**[Open the tool](https://www.gtokentool.com/en/bundle)** <!-- tool-cta -->

**GTokenTool's FOUR section** packs token creation and the first buys from several wallets into one bundle: the create transaction and each wallet's buy land in the same block whenever possible, which shrinks the window for someone to front-run you between launch and first buy.

You never **connect a browser wallet**. You import or generate the wallets in the page, they pay and create, and the private keys only ever sign locally.

## Video tutorial

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Before you start

1. A computer or a phone.
2. A BSC wallet ([MetaMask installation guide](../fu-zhu-xin-xi/install-metamask.md)).
3. Several **brand-new** wallet addresses: at least 1, which creates the token and pays. Add one more for every wallet you want in the first buy.
4. Enough BNB in wallet 1 to cover the service fee, the creation fee, and gas; leave about 0.001 BNB of gas in each of the others.
5. The buy amount for each wallet, in BNB or in the quote token you pick.

{% hint style="info" %}
The token names, addresses, and balances in the screenshots are samples. Substitute your own token and wallets when you run this.
{% endhint %}

## Steps

### 1. Open the FOUR section and check the network

Go to `https://www.gtokentool.com/bundle` and check that the network in the top-right corner is **BNB Chain**.

The FOUR section only runs on BNB Chain mainnet. If a banner at the top says BNB Chain only, switch networks first.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>The FOUR section: create a Four.meme token and make the first buys from several wallets in one block</p></figcaption></figure>

### 2. Fill in the token details and upload a logo

Under **Token info**, fill in:

* **Logo URL**: paste the `static.four.meme` image link you got after uploading on Four.meme, see the [FOURMEME logo upload guide](fourmeme-upload-a-logo.md). JPG / PNG / GIF / SVG are supported; keep the image under 1 MB.
* **Token name**: for example `Four Demo Token`.
* **Ticker**: for example `FOURDEMO`.
* **Description**: one sentence about the token.
* **Website / X / Telegram**: optional. Whatever you enter goes into the create parameters.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Token details and logo; the social links are optional</p></figcaption></figure>

### 3. Pick the quote token

**Quote token** defaults to **BNB**, which buys with BNB directly. You can also pick USDT, USD1, BUSD, U, DOGE, or FIST from the dropdown, or paste a token contract address.

On the right the page shows that pool's total raise, first-tier amount, and price ladder. Parameters differ from one quote token to the next; go with what the page shows.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Pick a quote token; the total raise and price ladder appear on the right</p></figcaption></figure>

### 4. Set the tax (optional)

Leave it off and you get a standard token, with no tax on buys or sells. For a tax token, tick **Enable taxes** and fill in:

* **Buy tax (%) / Sell tax (%)**: 1% to 10%.
* **Where the tax goes**: wallet (marketing/donations), burn, rewards (holder rewards), and liquidity (add liquidity). **The four must add up to exactly 100%**.
* **Wallet share receiving address**: required when the wallet share is not 0.
* **Minimum holding for rewards (tokens)**: holders must hold at least this many tokens to earn rewards, 10000 tokens minimum.

The page updates "Current total: x%" as you type and only lets you submit at exactly 100%.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>With tax on, the four allocations must total 100%</p></figcaption></figure>

### 5. Import or generate wallets

Under **Bulk wallets**, click **Generate wallets** or **Import wallets**:

* **Generate wallets**: enter how many, then click **Generate**. The wallets are encrypted and kept in your browser, so export the private keys and back them up right away.
* **Import wallets**: paste one private key per line.

Keep in mind:

* Use **fresh addresses** for every wallet.
* Wallet 1 creates the token and pays the full service fee, so it needs enough balance.
* Leave about 0.001 BNB in each wallet for the buy gas.
* Private keys sign locally only; nothing is uploaded and nothing is written to disk. Retire the wallets once you are done.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Wallet manager: paste private keys or generate new wallets</p></figcaption></figure>

### 6. Set the buy amount for each wallet

Fill in the **Buy amount (BNB)** column row by row. To give every wallet the same amount, use **Same buy amount for all** with **Apply to all**. To spend a wallet's whole balance, click **Max** on that row.

The page totals **Buy total (BNB)** and the service fee. With 3 wallets you send **5 transactions**: the create, the service fee, and 3 buys.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>3 wallets, each with its own buy amount</p></figcaption></figure>

### 7. Click **Launch & bundle**

Check the service fee and the buy total, then click **Launch & bundle**. The page runs these in order:

1. Sign in to the Four API.
2. Upload the logo, if you picked a local image.
3. Prepare the create parameters.
4. Work out the token address this create will produce.
5. Simulate the whole bundle: if any transaction fails, it stops and nothing is spent.
6. Sign locally and submit the transactions.

On success the page shows the **token contract address**. Copy it, or click **Go to volume bot** to carry that address into the bot.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Check the service fee and the buy total, then click Launch & bundle</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Created: every step shows Done, "5 submitted (3 of them buys)", and the token contract address</p></figcaption></figure>

## Results and notes

* The create, the service fee, and the first buys land in the same block whenever possible. Confirmation usually takes 1 to 2 minutes, but nothing guarantees you get the lowest price.
* The service fee is tiered per address: 0.03 BNB per address for 10 or fewer, 0.005 BNB per address above 10, all paid by wallet 1. The creation fee, the buy amounts, and each wallet's gas are extra.
* If any transaction fails simulation, the run stops and spends nothing. When it succeeds, save the token contract address shown on the page.
* A tax token's four allocations must total 100%, and they are hard to change after creation, so check them again before you submit.
* Private keys sign locally only. Use fresh wallets and retire them once the token is created.

## FAQ

### Q: What does this cost?

**A:** Tiered: **0.03 BNB per address** for 10 or fewer addresses, **0.005 BNB per address** for all of them once you go above 10, paid in one go by wallet 1. The creation fee, the buy amounts, and each wallet's gas are extra.

### Q: How much BNB do I need?

**A:** Wallet 1 has to cover the full service fee, the creation fee, its own buy amount, and gas. Every other wallet needs its buy amount plus about 0.001 BNB of gas. The service fee and **Buy total** figures on the page let you check the math.

### Q: Why do I get "simulation failed"?

**A:** Usually a wallet is short on BNB or on the quote token, or the tax allocation does not add up to 100%. The page says which transaction failed; top up and retry. Simulation costs nothing.

### Q: Where do I find the token after it is created?

**A:** The page shows the token contract address; paste it into Four.meme or a block explorer. Once the Four.meme bonding curve reaches 100%, the token migrates to PancakeSwap. Four.meme's own rules govern the details.

### Q: Standard token or tax token?

**A:** Leave **Enable taxes** unticked if you do not need a trading tax. Turn it on when you want marketing, rewards, burn, or liquidity mechanics. The four allocations must total 100%.

### Q: Are private keys safe?

**A:** Keys sign in your browser only and never reach a server. Use dedicated fresh wallets, retire them after creation, and never run this on a wallet that holds long-term assets.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
