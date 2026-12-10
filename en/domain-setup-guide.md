---
description: Buy a domain on GoDaddy and point it at your IDO site
---

# Domain setup guide

This guide has two parts: buy a domain on GoDaddy, point it at your GTokenTool IDO site, then bind the domain in the IDO console.

## Before you start

1. A GoDaddy account and a working payment method.
2. An IDO project you have already created (the console must show **Domain settings**).
3. A domain name you have settled on, for example `yourbrand.com`.

## Part 1. Buy a domain on GoDaddy

### 1. Open the GoDaddy website and create an account

[Go to the GoDaddy website](https://www.godaddy.com/)

### 2. Scroll to the bottom and pick a payment method

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>Pick a payment method</p></figcaption></figure>

### 3. Pick the domain you want and add it to cart

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>Pick a domain</p></figcaption></figure>

### 4. Click continue to open the cart

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>Open the cart</p></figcaption></figure>

### 5. Click **I'm ready to pay**

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>Ready to pay</p></figcaption></figure>

### 6. Complete the payment

Follow the on-screen prompts to pay. The domain then shows up under **My Products**.

## Part 2. Point the domain at your IDO site

### 1. Open the **My Products** page

[Go to the My Products page](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>My Products</p></figcaption></figure>

### 2. Select the domain you just bought and click **DNS**

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>Open DNS settings</p></figcaption></figure>

### 3. Click **Add new record**

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>Add a new record</p></figcaption></figure>

### 4. Fill in the record as shown and save

* Type: `CNAME`
* Name: `ido`
* Value: `dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>Fill in the CNAME record</p></figcaption></figure>

### 5. Bind the domain in the IDO console

Open **Domain settings** in the IDO console, enter `ido.yourdomain` (for example `ido.example.com`), and confirm.

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>Bind the domain in the console</p></figcaption></figure>

### 6. Wait for DNS to propagate

A newly bought domain can take about 1 hour to resolve, though 10 minutes is typical. Once it does, open `ido.yourdomain` and your IDO site loads.

## Results and notes

* Use a `CNAME` record, not an A record. The value is always `dns.gtokentool.com`.
* Enter only `ido` as the record name, with no domain suffix. The console binds the full address `ido.yourdomain`.
* DNS takes time on a new domain; 10 minutes to 1 hour is normal. If the site does not load in that window, don't keep editing the record.
* If it still does not load after 1 hour, check that the CNAME record saved, then ask in the official Telegram group.

## FAQ

### Q: How long does DNS take to propagate?

**A:** Usually about 10 minutes, up to 1 hour for a brand-new domain.

### Q: What goes in the CNAME value?

**A:** Always `dns.gtokentool.com`, with `ido` as the record name.

### Q: Why does the site still not load after binding?

**A:** Wait for DNS to propagate first, then confirm the console has `ido.yourdomain` and that no other record overrides the CNAME.

## Connect with GTokenTool

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
