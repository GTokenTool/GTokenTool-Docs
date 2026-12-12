---
description: "Create a website: fill in project details, pick a template, generate the copy, and publish after the quality checks."
---

# Create a website

**[Open the tool](https://www.gtokentool.com/en/site/new?chainId=56)** <!-- tool-cta -->

On the [Create website](https://www.gtokentool.com/site/new?chainId=56) page, fill in project details on the left and watch the preview on the right update live. Enter a contract address and the token name, symbol, and decimals are read automatically. The copy is generated for you first; edit it until you are happy, get every quality check green, then publish and your site is live at `{prefix}.gtokensite.com`.

Publishing is free for now. A custom domain has to be bought and pointed at us by you.

## Before you start

1. A browser wallet: MetaMask or any EVM wallet. Sites belong to a wallet address, so saving a draft, publishing, and deleting all need a signature; watch-only wallets cannot sign.
2. Project details: a project name (up to 6 characters) and a one-line description. Leave the description empty and one is filled from on-chain data.
3. Contract address (optional): filling it in reads the token name, symbol, and decimals. You can build the site without one; the page just shows no token data.
4. Domain prefix: letters, numbers, and hyphens only, first come first served. The default address is `{prefix}.gtokensite.com`. A custom domain is bought by you, with a CNAME record in DNS: host `www`, value `sites.gtokentool.com`.
5. Templates and themes: 3 templates (Coral Chain, Cartoon Token, Field Journal), each with 3 themes. The logo is optional; without one, a placeholder block is generated from the first letter of the project name.

## Steps

### 1. Connect your wallet

Open the publishing page and connect your wallet. Once the address shows in the top right, **Owner wallet** displays it, and every save and publish after that is signed with it.

<figure><img src="../../.gitbook/assets/en-ft-site-form.png" alt=""><figcaption><p>Details on the left, live preview on the right</p></figcaption></figure>

### 2. Fill in the project details

Fill in the project name, contract address (optional), network, project type, and one-line description, then enter a domain prefix or click **Use project name**. Upload a logo if you have one.

### 3. Pick a template and theme

Click a template under **Template**, then choose colours under **Theme**. The quality checklist on the right checks the template, copy, project name, compliance, and SEO as you go.

<figure><img src="../../.gitbook/assets/en-ft-site-templates.png" alt=""><figcaption><p>3 templates and 3 themes each, one click to switch</p></figcaption></figure>

### 4. Fine-tune the copy, SEO, and contact details

**Copy**, **SEO**, and **Contact** are generated for you by default and can be opened and edited. Contact details can stay empty; anything you add shows in the site footer. The compliance check blocks risky wording such as promised returns.

### 5. Set the domain and publish

Under **Publish**, confirm the subdomain prefix. To use your own domain, enter the custom domain and add the CNAME at your registrar as prompted.

Click **Publish site** (or **Save draft** first) and sign in your wallet. Publish once the quality checks are all green; the address afterwards is `{prefix}.gtokensite.com`.

<figure><img src="../../.gitbook/assets/en-ft-site-publish.png" alt=""><figcaption><p>Subdomain, custom domain, and the publish button</p></figcaption></figure>

## Results and notes

* The default address is `{prefix}.gtokensite.com`. A custom domain waits for DNS to resolve, usually 10 minutes and up to about an hour for a newly registered domain.
* Edit the draft and publish again: the live site updates from the same project, with no need to rebuild it.
* Sites belong to a wallet, so another wallet cannot see yours, and deleting also needs a signature.
* Publishing is free; the custom domain and its renewal are yours to handle.
* Do not promise returns or capital protection in the copy; the compliance check blocks it.

## FAQ

### Q: Do I need to know how to build a web page?

**A:** No. Pick a template and fill in project details; the page generates itself and you can edit the copy.

### Q: Where does the page content come from?

**A:** Name, symbol, total supply, and contract address are read on-chain, so the page cannot drift from the contract.

### Q: Will search engines index it?

**A:** Yes. The page outputs real HTML with its own metadata, and an SEO check runs before publishing.

### Q: Can I change it after publishing?

**A:** Yes. Edit the draft and publish again; the live site updates from the same project.

### Q: How do I set up a custom domain?

**A:** Buy the domain and add a CNAME record in DNS: host `www`, value `sites.gtokentool.com`. The domain opens the site only once it resolves.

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
