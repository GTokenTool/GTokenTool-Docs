---
description: "Create an IDO round: set the schedule, limits, exchange rate, and up to 8 referral levels, then pick a project website template."
---

# Create an IDO

**[Open the tool](https://www.gtokentool.com/en/idov2?chainId=56)** <!-- tool-cta -->

An IDO is how a project sells tokens to the public on-chain: users swap a chosen currency for project tokens at a fixed rate, the funds land in the receiving address you set in real time, and users claim their tokens on the IDO page after subscribing.

Creating an IDO covers the essentials: schedule, limits, exchange rate, and referral rewards. The project name, logo, banner, social links, and project token are added in the console afterwards. The platform charges a 2% fee on funds raised.



## Before you start

1. An EVM wallet ([MetaMask install guide](../fu-zhu-xin-xi/install-metamask.md)) with native coin for the deployment fee and gas.
2. Decide what users pay with (BNB or an ERC-20).
3. If you enable referral rewards paid in project tokens, have those tokens ready and deposit them in the console.
4. Project assets: name, logo, banner, website, and social links. You can add these in the console after creating.
5. Optional: a domain of your own. Prepare it when you want to present the project as a website; it is not needed to create the IDO.

## Steps

### 1. Connect your wallet and pick a network

Open [https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56), connect your wallet, and pick a network. The deployment fee and platform fee both display in the current network's currency.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Fill in the IDO parameters</p></figcaption></figure>

### 2. Set the start and end times

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Set when subscriptions open and close</p></figcaption></figure>

* **Start time:** users can subscribe from this moment on.
* **End time:** must be later than the start time.

Both can be changed in the console after creation.

### 3. Choose what users pay and at what rate

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Choose the payment currency and exchange rate</p></figcaption></figure>

* **Payment currency (fundraising token):** what users buy with. Pick BNB or enter any ERC-20 address. This is not the project token users end up holding.
* **Minimum / maximum purchase:** the lowest and highest amount per address. Leave empty for no limit.
* **Exchange rate:** how many project tokens one unit of the payment currency buys. Enter `10000` and 1 BNB = 10000 project tokens. The rate cannot be changed after creation.
* **Receiving address:** the funds users send arrive here in real time.

### 4. Set referral rewards (optional)

Turn on **Referral rewards** to set up to **8 levels**. Each level pays a percentage of what the user subscribes to the referrer at that level, with a maximum of 100% per level.

Choose one payout currency:

* **Pay instantly in the payment currency:** referral rewards go to the referrer in the payment currency the moment the user subscribes.
* **Pay in project tokens:** rewards are converted into project tokens and claimed together with the user's own allocation. This requires binding the project token and depositing it in the console first.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Set up referral reward levels</p></figcaption></figure>

### 5. Vanity address (optional)

In **Vanity address**, enter a hex suffix and click `Start scanning`; the page searches in the background for a contract address that ends in those characters. You can also create without scanning, which uses an address generated from the timestamp.

### 6. Choose a project website template

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Choose a project website template</p></figcaption></figure>

At creation you can pick a project website template for this IDO round, and the console uses the same one by default:

* **#1 Classic single column:** pure black, minimal.
* **#2 Deep space console:** black and gold, poster on the left, buy panel on the right.
* **#3 Aurora:** deep-space gradients and glassmorphism.
* **#4 Quiet order:** rice-paper calm, a full-width poster with the subscribe card on the right.
* **#5 Vision:** creamy paper texture, scrolling visuals with the subscribe panel on the right.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Choose a project website template</p></figcaption></figure>

### 7. Check the fees and create

The bottom of the page shows the deployment service fee and the 2% platform fee on funds raised. Once the parameters are right, click `Create IDO` and pay the deployment fee and gas in your wallet.

On success the page assigns this IDO round a temporary domain you can open to view the project website.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Check the fees, then create the IDO</p></figcaption></figure>

## Results and notes

Open [My IDOs](https://www.gtokentool.com/idov2/list?chainId=56), select this round, and open its console to continue:

* **Add project details:** name, description, logo, banner, website, Telegram, Twitter, and more, all shown on the project website.
* **Adjust schedule and limits:** start and end times, minimum and maximum purchase per address, and the receiving address.
* **Bind the project token and deposit it:** set the token address users eventually claim and deposit tokens into the reward pool. You can also choose whether users claim immediately.
* **Toggle the switches:** repeat purchases, no-purchase mode (referral rewards without joining the IDO), show total raised, virtual private-sale amount, and more.
* **Edit referral rewards:** the levels stay adjustable.
* **Bind your own domain:** buy a domain from a registrar and set the DNS records the console asks for; once bound, the project website opens on your domain. If you need help with DNS, contact an admin.

## FAQ

### Q: Does the money users put in go to the platform first?

**A:** No. Funds go straight to the receiving address you set, and the platform takes a 2% fee on the amount raised when payment is made.

### Q: Can I change the exchange rate after creating?

**A:** No. The rate is fixed at creation, so changing it means creating a new IDO round. Schedule, limits, and receiving address can be adjusted in the console.

### Q: When can users claim their project tokens?

**A:** You have to bind the project token and deposit it into the reward pool first; payouts then follow the claim-immediately setting. Without that, or with an empty pool, users cannot claim.

### Q: How many referral levels are there, and what are they paid in?

**A:** Up to 8 levels. Rewards can be paid instantly in the payment currency, or converted into project tokens and paid out when the user claims.

### Q: Can I change the IDO domain?

**A:** Yes. You get a temporary domain first; once you bind your own, the project website opens on it. You buy and resolve the domain yourself at a registrar.

### Q: What usually makes IDO creation fail?

**A:** The usual causes are an end time earlier than the start time, a payment currency address that cannot be read, a badly formatted rate or limit, an invalid receiving address, or not enough native coin to pay the fees. The page lists the specific reason before you submit.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest with caution.**
