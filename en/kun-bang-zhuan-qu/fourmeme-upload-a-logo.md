---
description: Upload the logo somewhere publicly reachable, such as Four.meme, get the static link, then paste it into the GTokenTool FOUR section.
---

# Upload a logo for Four.meme

**[Open the tool](https://www.gtokentool.com/en/bundle)** <!-- tool-cta -->

The GTokenTool FOUR section does not store images. Upload the logo to Four.meme (or any other publicly reachable image host) first, grab an image link of the `https://static.four.meme/...` kind, then paste that link into the Logo URL field in the FOUR section.

## Before you start

1. A logo image: JPG / PNG / GIF / SVG, ideally no more than 1 MB.
2. A browser that can open the Four.meme create page.
3. A BSC wallet ([MetaMask installation guide](../fu-zhu-xin-xi/install-metamask.md)).
4. The GTokenTool FOUR section: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Steps

### 1. Upload the image on Four.meme and copy the static link

Open the Four.meme create page and upload the logo. Press F12 to open the browser devtools, switch to the Network panel, filter for `static.four.meme`, and copy the image URL returned after the upload.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>After uploading the image on Four.meme, find the static.four.meme link in the Network panel</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>Copy the image link</p></figcaption></figure>

The Four.meme page may get redesigned; all you need is an image link that opens directly in an incognito window.

### 2. Paste the link into the FOUR section and finish creating

Open the [FOUR section](https://www.gtokentool.com/bundle) and paste the link into the **Paste image link** box under **Token info**, in the **Logo URL** field.

Once the preview on the left renders correctly, fill in the token name, ticker, and description, then finish with the [Create a Four.meme token with bundled buys](four-create-a-token-with-bundled-buys.md) guide.

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>Token info in the FOUR section: the static.four.meme link pasted into Logo URL, with the preview rendered</p></figcaption></figure>

## Results and notes

* The image lives on Four.meme or on the host you picked, never on GTokenTool. GTokenTool only passes the link into the create parameters.
* The link has to be a public `https://` address. `blob:` URLs, local file paths, and links that require a login will not work.
* `static.four.meme` links are the most reliable. With another host, check first that the link opens in an incognito window.
* Keep images under 1 MB; JPG / PNG / GIF / SVG are supported.
* Check the preview once more before you submit. Changing the logo after creation may be limited by Four.meme's rules.

## FAQ

### Q: Where do I upload the logo?

**A:** On the Four.meme create page, then grab the `static.four.meme` link as in step 1. Another public image host works too, as long as you get a link that opens directly.

### Q: What format should the link be?

**A:** `https://static.four.meme/...` is recommended. Any other `https://` image link also works, but it has to be publicly reachable.

### Q: The preview does not show after I paste the link?

**A:** Check that the link opens in an incognito window and is not a `blob:` URL or a local path. If it does not open, upload the image again and copy the new link.

### Q: How big should the image be?

**A:** Under 1 MB is best, and square images look sharpest. Supported formats: JPG / PNG / GIF / SVG.

### Q: Can I change the logo after creating the token?

**A:** That depends on Four.meme's rules and on whether the token contract allows metadata updates. Confirm the preview before you submit so you do not have to change it later.

## Connect with GTokenTool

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
