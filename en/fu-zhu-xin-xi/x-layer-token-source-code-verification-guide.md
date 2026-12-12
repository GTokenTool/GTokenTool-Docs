---
description: Verify an X Layer token on the OKLink explorer
---

# X Layer token source-code verification guide

**[Open the tool](https://www.gtokentool.com/en/managetokens?chainId=196)** <!-- tool-cta -->

Plenty of people create a token on GTokenTool and have no idea how to open-source it. This guide walks you through source-code verification for an X Layer (OKX chain) token.

## **What does open-source mean?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Open-source means publishing the full contract code so anyone can read it in a block explorer. That makes it plain whether the code hides a backdoor, and it is the reason to do it: it lets users trust what they are buying.

## **X Layer token verification steps** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. Open the token management page** First, open the token management page: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Once it loads, select X Layer and connect your wallet.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Connect your wallet and select X Layer</p></figcaption></figure>

### **2. Select your token to open its console**

### **3. Click "Go to block explorer"**

### **4. Click "Contract"**

### **5. Click "Verify contract"**

### 6. Fill in the parameters

**Contract address:** enter the token contract address.

**Compiler type:** Solidity(SingleFile)

**Compiler version:** v0.8.6+commit.11564f7e

When everything is filled in, click `Next`.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Fill in the contract address and choose the compiler type</p></figcaption></figure>

### 7. Choose the matching options

**Optimization:** Yes

**Runs:** 200

**Via IR:** No

**License type:** MIT License (MIT)

**EVM version:** Default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Set optimization to Yes with 200 runs and via IR to No</p></figcaption></figure>

### 8. Copy the source code

Back in the console, click `Copy source code`.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Copy the source code</p></figcaption></figure>

With the code copied, paste it into the verification page.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Paste the contract source code into the box</p></figcaption></figure>

### 9. Click "Submit"

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Choose MIT License (MIT) and click Submit</p></figcaption></figure>

Give it a moment and verification goes through.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Verification succeeded</p></figcaption></figure>

Click the contract address, then open the `Contract` tab, and you can see the contract is now open-source.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Contract source code verified</p></figcaption></figure>

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
