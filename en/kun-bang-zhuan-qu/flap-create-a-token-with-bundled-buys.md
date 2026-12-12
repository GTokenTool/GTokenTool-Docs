---
description: Create a Flap token and make the first buys from several wallets in the same block. Bundle bonding-curve buys only, or launch straight to PancakeSwap, with standard or tax tokens, an optional vault, and vanity addresses.
---

# Create a Flap token with bundled buys

**[Open the tool](https://www.gtokentool.com/en/flap)** <!-- tool-cta -->

**GTokenTool's Flap bonding curve** bundles Flap token creation with bonding-curve buys from several wallets, so both land in the same block whenever possible. There are two launch modes:

* **Bonding curve only**: creation and the bonding-curve buys happen in the same block, and the token never moves to the external market.
* **Create and launch to PancakeSwap**: once the bonding curve sells out, the first buys continue on PancakeSwap (needs at least 3 wallets).

You never **connect a browser wallet**. You import or generate the wallets in the page, they pay and create, and the private keys only ever sign locally.

## Video tutorial

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Before you start

1. A computer or a phone.
2. A BSC wallet ([MetaMask installation guide](../fu-zhu-xin-xi/install-metamask.md)).
3. Several **brand-new** wallet addresses: wallet 1 creates the token and pays. Bonding curve only works with 1 wallet; a PancakeSwap launch needs at least 3 (1 creates, 1 buys on the curve, 1 buys on PancakeSwap).
4. Enough BNB in wallet 1 to cover the service fee, the creation fee, and gas; leave about 0.001 BNB of gas in each of the others.
5. The buy amount for each wallet.

{% hint style="info" %}
The token names, addresses, and balances in the screenshots are samples. Substitute your own token and wallets when you run this.
{% endhint %}

## Steps

### 1. Open the Flap bonding curve and pick a launch mode

Go to `https://www.gtokentool.com/flap` and check that the network in the top-right corner is **BNB Chain**.

Under **Launch mode**, choose:

* **Bonding curve only**: creation plus bonding-curve buys, with nothing on the external market.
* **Create and launch to PancakeSwap**: fill the bonding curve, then continue with the first buys on PancakeSwap. Needs at least 3 wallets (1 creates, 1 for the curve, 1 for PancakeSwap).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Flap Bundles: the network reads BNB Chain, then the launch steps and Launch mode section</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Launch mode: Curve-only bundle, or Launch & continue to DEX</p></figcaption></figure>

### 2. Prepare the wallets

Under **Batch wallets**, click **Generate wallets** or **Import wallets**:

* **Generate wallets**: enter how many, then click **Generate**. The wallets are encrypted and kept in your browser, so export the private keys and back them up right away.
* **Import wallets**: paste one private key per line.

Wallet 1 creates the token and pays the full service fee. Leave about 0.001 BNB of gas in each wallet, then click **Next**.

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Set up wallets: Import wallets or Generate wallets; wallet 1 is the Sign in / pay wallet</p></figcaption></figure>

### 3. Fill in the token details

Under **Token info**, fill in:

* **Logo / media URL**: upload an image or paste a link. JPG / PNG / GIF / SVG and others are supported; keep it under 1M.
* **Token name / Ticker / Description**.
* **Quote token**: defaults to BNB (the native coin). You can also pick one of the listed tokens or stock tokens, or paste a token contract address.
* **Website / X / Telegram**: optional.

Once the form is valid, **Next** becomes clickable; if the image or the name is missing, the wizard tells you what is missing at the top.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Token details: logo, name, symbol, description, quote token, and social links</p></figcaption></figure>

### 4. Set the tax (optional)

Skip this step if you do not need a trading tax. For a tax token, tick **Enable tax** and fill in:

* **Buy tax / Sell tax**: 1% to 10%.
* **"Mine, withdraw, sell" protection period**: 0 to 365 days; 0 turns it off.
* **Tax allocation**: wallet share, burn, rewards, and liquidity. **The four must add up to exactly 100%**.
* **Receiving wallet**: required when the wallet share is not 0.
* **Minimum holding for rewards**: 10000 tokens by default.
* **Reward token**: the raise token, this token, or a custom token.

The page updates "Current total: x%" as you type and only lets you continue at 100%.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>Tax allocation: Wallet share, Burn, Rewards, and Liquidity at "Current total 100% (ready to submit)"</p></figcaption></figure>

### 5. Enable a vault (optional)

If your tax has to follow a vault's rules, tick **Enable vault** under **Show more settings**. A vault requires tax to be on first, with BNB as the quote token.

Order of work: pick a vault factory (or paste an address), click **Load vault parameters**, fill in the fields the vault expects, then continue. Leave it unticked if you do not need a vault.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>Vault: Enable vault stays optional, and it needs tax on with BNB as the quote token</p></figcaption></figure>

### 6. Set the buys

On the **Set buys** step the page splits the wallets into a bonding-curve group and a PancakeSwap group (only the curve group if you chose bonding curve only):

* Every participating wallet needs a **buy amount above 0**.
* For the same amount everywhere, use **Uniform buy amount** with **Apply to all**.
* To spend each balance, click **Max all by balance**.
* Standard tokens cap a **single wallet at about 2% of total supply**. If you want to fill the curve in one pass, the page says how many more wallets you need and can generate them for you.
* Tax tokens have no per-wallet cap, so the last buy fills the curve.

Wallet 1 creates the token and pays the full service fee, and it can buy as well. The remaining wallets are assigned to the curve and to PancakeSwap in order.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Buy settings: a Buy amount (BNB) per wallet row; the service fee line shows it is paid by wallet 1</p></figcaption></figure>

### 7. Check the setup and create

On the **Review and create** step, click **Check configuration** first:

* The check mines the vanity address this create needs (suffix 7777 for tax tokens, 8888 for standard tokens; the tool does the mining).
* It simulates every transaction in the bundle. **Passing the check sends no transaction and charges nothing.**
* **Confirm and create** only becomes clickable after the check passes.

Click **Confirm and create** and the page signs locally and submits: the platform service fee, the token creation, and every wallet's buy go into one bundle. On success it shows "Submitted x transactions" and the token contract address for this launch.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Review & create: click Review settings first; Create stays greyed out until the check passes</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Check passed: "All checks passed. Ready to launch." and "Nothing was charged."</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Created: "5 submitted (3 of them buys)" and the token contract address</p></figcaption></figure>

## Results and notes

* Bonding curve only stops at creation plus bonding-curve buys. Create and launch to PancakeSwap continues with the first PancakeSwap buys and needs at least 3 wallets.
* A standard token caps each wallet at about 2% of total supply, so filling the curve takes several wallets. Tax tokens have no such cap.
* The tool mines the vanity suffix for you: 7777 for tax tokens, 8888 for standard tokens. Check configuration only computes and simulates; it sends no transaction and charges nothing.
* The service fee is 0.03 BNB per address for 10 or fewer, 0.005 BNB per address above 10, paid by wallet 1. Gas and the buy amounts are extra.
* Private keys sign locally only. Use fresh wallets and retire them once the token is created.

## FAQ

### Q: Which launch mode should I pick?

**A:** If creation and the first buy only need to happen on the bonding curve, pick **Bonding curve only**. If you want first buys on PancakeSwap as soon as the curve fills, pick **Create and launch to PancakeSwap** and prepare at least 3 wallets.

### Q: Why does a standard token say I need more wallets?

**A:** A standard token caps each wallet at about 2% of total supply, so filling the curve means spreading the buys across enough wallets. The page says how many are missing and can generate them. Tax tokens do not have this cap.

### Q: What does this cost?

**A:** Tiered: **0.03 BNB per address** for 10 or fewer addresses, **0.005 BNB per address** for all of them once you go above 10, paid in one go by wallet 1. The creation fee, the buy amounts, and each wallet's gas are extra.

### Q: Does **Check configuration** cost anything?

**A:** No. It only mines the vanity address and simulates the bundle; it sends no transaction and charges nothing. The real submission happens when you click **Confirm and create** after the check passes.

### Q: What is a vanity address?

**A:** Flap requires the created token address to end in a fixed suffix: 7777 for tax tokens, 8888 for standard tokens. The tool mines the salt for it during **Check configuration**, so you never do it by hand.

### Q: Do I have to enable a vault?

**A:** No. A vault is an advanced feature that configures the tax according to the selected vault's rules, and it requires tax to be on with a BNB quote token. For an ordinary launch, leave it unticked.

### Q: Are private keys safe?

**A:** Keys sign in your browser only and never reach a server. Use dedicated fresh wallets and retire them after creation.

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
