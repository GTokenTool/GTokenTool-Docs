---
description: "Install and use Sui Wallet (now Slush): browser extension and mobile app."
---

# Sui Wallet setup and usage

Sui Wallet is the official Sui wallet, now renamed **Slush**. It comes as a browser extension and a mobile app. It holds SUI and other Sui tokens, connects to dApps, and switches between Mainnet, Testnet, and Devnet.

This guide walks through setup with the official extension and the mobile app. If you were thinking of using another extension wallet, note that Suiet shut down in November 2026 and is no longer recommended.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Chrome or another Chromium-based browser, or Google Play on an Android device.
2. A network connection that can reach the Chrome Web Store or Google Play.
3. A way to back up the recovery phrase offline. The password unlocks the wallet; the recovery phrase restores it. Keep both safe.

## Steps

### 1. Install the official wallet extension

Open the Chrome Web Store, search for `Sui Wallet` or `Slush`, pick the official listing, and click **Add to Chrome**:

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

Once installed, open the wallet from the extensions bar in the top right of the browser:

<figure><img src="../.gitbook/assets/sui-wallet-welcome.png" alt="Slush wallet welcome screen"><figcaption><p>Slush (formerly Sui Wallet) welcome screen</p></figcaption></figure>

### 2. Create or import an account

Click `Get started`. You can sign in with a phone number or email, or click `Skip` to choose how to create the account:

* **Social login**: sign in with Google, Apple, Facebook, or Twitch
* **Passphrase**: create or import a 12-word recovery phrase (recommended; the wallet stays in your control)
* **Private key**: import an existing account with its private key
* **Ledger**: connect a hardware wallet

<figure><img src="../.gitbook/assets/sui-wallet-create-account.png" alt="Choose how to create the account"><figcaption><p>Choose how to create the account: social login / 12-word phrase / private key / Ledger</p></figcaption></figure>

### 3. Back up the recovery phrase and set a password

Choose `Passphrase → Create` and the wallet generates a 12-word recovery phrase. Write the words down in order somewhere offline; do not screenshot them or send them through chat apps. Once it is saved, tick `I saved my passphrase` and click `Next`.

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="Save the 12-word recovery phrase"><figcaption><p>Save the 12-word recovery phrase (illustration; words masked)</p></figcaption></figure>

Then set the wallet password. It unlocks the wallet and confirms transactions, but it cannot restore the wallet in place of the recovery phrase.

### 4. The wallet home screen

Setup finishes on the wallet home screen. The left side lists `Home / Earn / Activity / Apps / Profile`, and the current address sits at the bottom left; click the copy icon to copy the full address.

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Slush wallet home screen"><figcaption><p>Wallet home screen (illustration shown on Devnet)</p></figcaption></figure>

### 5. Switch networks (developers)

Click `Profile` → `Network` in the bottom left to switch between `Mainnet / Testnet / Devnet`:

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="Switch networks"><figcaption><p>Profile → Network switches Mainnet / Testnet / Devnet</p></figcaption></figure>

* Use `Mainnet` for real token launches and trades.
* Get test SUI on Testnet and Devnet from the official Sui faucet: [https://faucet.sui.io/](https://faucet.sui.io/).

### 6. Use the mobile app

The official wallet is now branded **Slush** (formerly Sui Wallet):

* On Android, search for "Slush" on Google Play; on iOS, search for "Slush" on the App Store.
* The legacy Sui Wallet loses support on **February 17, 2026**, so use the new Slush instead.
* Account creation on mobile works the same as the extension: choose "Passphrase" to create or import a 12-word account (social login and private key import also work), save the recovery phrase, and set a password.
* Developers switch Mainnet / Testnet / Devnet under "Profile → Network" and get test SUI from the official Sui faucet: [https://faucet.sui.io/](https://faucet.sui.io/).

<figure><img src="../.gitbook/assets/sui-wallet-mobile-welcome.png" alt="Slush mobile welcome screen"><figcaption><p>Slush mobile: welcome screen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/sui-wallet-mobile-create.png" alt="Slush mobile account creation"><figcaption><p>Slush mobile: choose how to create the account</p></figcaption></figure>

## Results and notes

* Keep both the password and the recovery phrase safe. The password unlocks the wallet, the recovery phrase restores it, and neither can be recovered if lost.
* Once the extension is installed, go back to the GTokenTool page, click **Connect wallet**, and pick Sui Wallet (Slush).
* Testnet SUI has no real value. Real token launches and trades on Mainnet need real SUI.
* The official wallet is now called Slush, so searching for `Sui Wallet` or `Slush` both find it.
* Use a device you trust. Do not create a wallet in an incognito window or on a public computer.

## FAQ

### Q: How do Sui Wallet and Slush relate?

**A:** They are the same official wallet; Slush is the new brand name, and the extension and mobile app come from the same team.

### Q: Can I still use Suiet?

**A:** No. Suiet shut down on November 14, 2026, and its Chrome extension is offline. Switch to Sui Wallet (Slush) or another wallet that supports Sui.

### Q: Can I use SUI from the faucet?

**A:** Only on Testnet / Devnet, and it has no real value. Launching on Mainnet needs real SUI.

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
