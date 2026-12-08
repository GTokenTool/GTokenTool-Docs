---
description: Revoking the authorities to update, freeze and mint Solana tokens
icon: lock
---

# Solana-autoriteiten beheren (mint, freeze, revoke)

### Videohandleiding

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Solana-autoriteiten beheren (mint, freeze, revoke)

The **GTokenTool** platform's **Solana Revoke Token Authority** tool allows project managers to permanently renounce minting, freezing, or metadata update rights with zero coding. By locking these authorities, it enhances investor trust and ensures project decentralization. This high-speed, secure utility provides a professional advantage for teams aiming to demonstrate long-term commitment and transparency. It is the ideal solution for developers seeking to build community confidence on the Solana network.

### Kernoverzicht: Solana Revoke Token Authority

* **Functional Positioning: Trust-Building & Decentralization Utility.** This tool serves as a professional gateway for project teams to demonstrate long-term commitment and transparency on the Solana network.
* **Primary Purpose:** It enables project managers to permanently renounce specific token rights with zero coding, effectively locking the token configuration to enhance investor confidence.
* **Core Features:**
  * **No-Code Authority Revocation:** Easily renounce minting, freezing, or metadata update rights without any programming knowledge.
  * **Investor Trust Enhancement:** Provides a verifiable on-chain method to prove project decentralization.
  * **High-Speed Security:** Delivers a rapid and secure way to execute permanent authority changes.
  * **Professional Transparency:** Offers teams a high-efficiency advantage for establishing community trust during project growth.
* **Target Audience:** Developers and project leads seeking a reliable way to secure their token ecosystem and build community credibility.

***

After Solana token is created, there will be 3 authorities: Revoke Update Authority, Revoke Freeze Authority and Revoke Mint Authority.

* **Revoke Update Authority**: Revoking update authority means you will not be able to modify the token metadata. It indeed makes investors feel more secure.
* **Revoke Freeze Authority:** Revoking freeze authority removes control over specific account actions. GTokenTool supports markets for tokens with this authority retained.
* **Revoke Mint Authority:** Revoking minting authority is essential for investor security and token success, preventing further token supply.

{% hint style="success" %}
If the token is issued on GTokenTool and the logo has been uploaded, it will have these three authorities. If the token is issued on other platforms, it may have 2 authorities or 1 authority. Of course, no matter where you create and issue the token, you can revoke the authorities through GTokenTool.
{% endhint %}

<mark style="background-color:green;">Same operation steps for SPL-Token-2022 and NFT authority waiver.</mark>

### Solana Revoke Token Authority Steps

#### 1. Enter token management page and connect wallet

Go to the token management page, connect your wallet, and select <mark style="color:purple;">Main</mark> node. Here is a demonstration using the test network.

Token Management link: [https://sol.gtokentool.com/nl/Token/management](https://sol.gtokentool.com/nl/Token/management)

Select the token you want to update, and click "`Permission`" to enter the change page.

#### 2. Page Information

**Token Model**: SPL-Token

**Name**: GTEST

**Supply**: 1000

**Mint Token**: You can mint when you have the right to issue additional tokens. Fill in the minting quantity, click the "`Mint`" button on the right, and the wallet will pop up and click `Confirm`. If the supply does not change in time, please refresh the page.

**Block**: You can freeze any address so that it cannot be transferred or sold. Enter the wallet address and only one address can be entered at a time. Click "`Add`" on the right to add the wallet address to the blacklist.

**Unblock**: Enter the previously blacklisted wallet address and only enter one address at a time. Click "`Remove`" on the right to remove the previously blacklisted wallet.

#### 3. Check Corresponding Authority

If the authority of the token is a button, it means that you have the authority corresponding to the token and you can revoke the authority normally.

If the token authorities show that there is no permission to freeze/mint/update this token, it means that your current wallet address does not have the corresponding authority for this token. Then you cannot revoke the authority and can only operate on the authorities you have.

If the text in the picture below appears among the three authorities, it means that you do not have any authorities for this token.

#### 4. Select the authority you want to revoke

Click the corresponding button, and then click "`Confirm`". The wallet page will pop up and you will complete the operation of revoking authorities after clicking.

{% hint style="warning" %}
**Tip**: You need to operate the authority button before clicking the "`Confirm`" button, otherwise you cannot click the "`Confirm`" button.
{% endhint %}

***

### ❓FAQ

#### Q: Can token authorities be restored after being revoked?

**A:** No. Once the authorities are revoked, the operation takes effect permanently and cannot be undone.

#### Q: Why revoke authorities?

**A:** Revoking authorities can improve project transparency, strengthen community trust, and attract more investors.

#### Q: Which authorities are the most important to revoke?

**A:** Usually the Mint and Freeze pauthorities, which ensure the security of token supply and account operations.

#### Q: Will revoking authorities affect token transactions?

**A:** No. Normal token trading and transfers will not be affected.

***

#### 🤝 Connect with GTokenTool <a href="#connect-with-gtokentool" id="connect-with-gtokentool"></a>

* 💬 **Telegram Community:** [Click to join our official group](https://t.me/GToken_EN)
* 💻 **Official Website:** [Visit our official site for full features](https://gtokentool.com/)
* 🐦 **Twitter (X):** [Follow us for the latest updates](https://twitter.com/GTokenTool)
* 📺 **Video Tutorials:** [Subscribe to our YouTube Channel](https://www.youtube.com/@GTokenTool)

> ⚠️ **Risk Warning & Disclaimer**
>
> GTokenTool reserves the right to modify this notice without prior notice. All platform information is for reference only. We do not endorse any virtual assets or activities. Virtual assets are highly volatile and carry significant financial risk. Please invest with caution and conduct your own due diligence.

<figure><img src="../../.gitbook/assets/nl-M0kPbE1KuEacJkqN6xj4-image.png" alt=""><figcaption><p>连接钱包并选择主网</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nl-FkKEwVHnNMqdgxmUJmKu-image.png" alt=""><figcaption><p>输入代币信息并加载</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nl-aoPWbyv4IGKvXzeugBpA-image.png" alt=""><figcaption><p>权限未放弃效果</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nl-qjcEAfluNV9LS9esOWpr-image.png" alt=""><figcaption><p>已放弃效果</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nl-nCSb720Fw5Yvse9AILJZ-image.png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/nl-U4USZ0Hns7RtALrYUgF6-image.png" alt=""><figcaption><p>操作提示成功</p></figcaption></figure>

### GTokenTool verbinden

* **Telegram**: [Word lid van de groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons](https://x.com/gtokentool)
* **Documentatie**: [docs.gtokentool.com](https://docs.gtokentool.com/)
* **YouTube**: [GTokenTool-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicodisclaimer**
>
> Informatie is alleen ter referentie. GTokenTool beveelt geen assets aan en geeft geen garanties. Prijzen zijn volatiel — investeer voorzichtig.
