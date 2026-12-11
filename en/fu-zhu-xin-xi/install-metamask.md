---
description: Install MetaMask from the official site, create or import a wallet, back up your recovery phrase, and add the BNB Chain network.
---

# Install MetaMask

MetaMask is a browser extension wallet for Chrome, Edge, Brave, and Firefox, and it also has a mobile app. Your private keys and recovery phrase stay on your own device: GTokenTool does not and cannot hold them for you.

This guide covers a fresh install on a desktop browser and adds the **BNB Chain** network. Notes for the mobile app are at the end.

## Video tutorial

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## Before you start

1. A computer with Chrome, Edge, Brave, or Firefox installed.
2. About 10 minutes, plus an **offline** place to write down your recovery phrase (pen and paper is fine).
3. A little BNB for gas on later on-chain actions. Installing the wallet itself is free.

{% hint style="warning" %}
Install only from `metamask.io` or your browser's official store. Search results can include fake extensions using the same name, so check that the publisher is **metamask.io** before you install.
{% endhint %}

## Steps

### 1. Install the browser extension

Open the [MetaMask download page](https://metamask.io/download/) and pick your browser, or search the Chrome Web Store for **MetaMask**.

Check for the fox logo and the `metamask.io` publisher, then click **Add to Chrome** → **Add extension**. Once it installs, pin the icon to your browser toolbar so it is one click away next time.

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Search the Chrome Web Store for MetaMask and check the publisher is metamask.io</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>Pick Chrome on the MetaMask download page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>Click Add extension in the browser prompt</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>When the install finishes, pin the MetaMask icon to the toolbar</p></figcaption></figure>

### 2. Create a new wallet or import an existing one

When you open MetaMask for the first time, choose one:

* **Create a new wallet**: starts a brand new wallet, the right choice if this is your first.
* **Import a wallet**: pick this if you already have a recovery phrase or private key. Enter the 12 words and your wallet is restored.

A new wallet asks you to set a **password**. It only unlocks MetaMask on this device; it is not your recovery phrase and not an on-chain password. If you forget it, import the wallet again with your recovery phrase.

### 3. Back up your recovery phrase

After you create the wallet, MetaMask shows 12 English words. That is your **Secret Recovery Phrase**, and it is the only proof of ownership you have:

* Write the words down in order on paper and keep them where only you can get to them.
* No screenshots, no cloud drives, no chat apps.
* Anyone who gets those 12 words can move every asset in the wallet.
* Click the words in order to confirm, then you land in the wallet.

{% hint style="danger" %}
If you lose the phrase, the wallet and its assets are gone for good. If it leaks, you have effectively handed the wallet to someone else. GTokenTool support will never ask for your recovery phrase or private key.
{% endhint %}

### 4. Add the BNB Chain network

MetaMask starts on Ethereum. Click the network selector at the top of the wallet and look for **Binance Smart Chain / BNB Chain** in the list:

* If it shows **Add**, click it and approve the request in the wallet popup.
* If it is already enabled, just select it.

Once you switch to BNB Chain your address stays the same and the balance unit becomes BNB.

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>Click the network selector at the top of the wallet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>Find Binance Smart Chain in the list and click Add</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>Check the network details in the wallet popup and click Approve</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Switch to Binance Smart Chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>The address stays the same and the balance is now shown in BNB</p></figcaption></figure>

{% hint style="info" %}
If BNB Chain is not in the list, click **Add a custom network** and fill in:

* Network name: BNB Chain
* RPC URL: `https://bsc-dataseed.binance.org/`
* Chain ID: `56`
* Currency symbol: `BNB`
* Block explorer: `https://bscscan.com`

Save, then switch to the network.
{% endhint %}

### 5. Mobile app (optional)

On mobile, search **MetaMask** in the App Store or Google Play and check the publisher, or scan the QR code on the download page.

Your phone and computer can share one wallet: choose **Import a wallet** on the phone, enter the same 12 words, and you see the same address and assets. Never enter your recovery phrase on someone else's phone or a device you do not trust.

## Results and notes

* The MetaMask icon is in your browser toolbar, the network is set to **BNB Chain**, and your address starts with `0x`.
* When you withdraw BNB from an exchange to this address, choose **BNB Chain (BEP-20)** as the network. Pick the wrong network and the funds may never arrive.
* Keep your recovery phrase offline. If you suspect it leaked, create a new wallet right away and move your assets over.
* The wallet is free to install; you only need BNB for gas on on-chain actions.

## FAQ

### Q: I cannot find the MetaMask icon after installing

**A:** Click the extensions icon in the top right of your browser, find MetaMask in the list, and click the pin button next to it. You can also open `chrome://extensions` to confirm the extension is enabled.

### Q: I forgot my login password

**A:** The password only unlocks MetaMask on this device. On the MetaMask login screen, choose **Forgot password**, then import the wallet with your recovery phrase and set a new password.

### Q: Can I recover a lost recovery phrase

**A:** No. The phrase is the only proof of ownership, and neither MetaMask nor GTokenTool can recover it. Always back it up offline when you create the wallet.

### Q: Why does my wallet show 0 BNB

**A:** A new wallet has no balance, which is expected. The balance appears once you send BNB in from an exchange or another wallet; choose BNB Chain as the network when you send.

### Q: Do I have to add BNB Chain

**A:** You do if you want to use GTokenTool's BSC tools. Recent versions of MetaMask usually list BNB Chain already, so select it or click **Add**.

### Q: Are the desktop and mobile wallets the same wallet

**A:** Import the same recovery phrase and it is one wallet with one address. Without importing, they are two separate wallets.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
