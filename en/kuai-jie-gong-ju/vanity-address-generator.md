---
description: "Vanity contract address tool: scan CREATE2 salts for an address with a prefix or suffix you choose, and see the result before you deploy"
---

# Vanity contract address tool

Note: install the MetaMask browser extension first. Guide: [Installing MetaMask](../fu-zhu-xin-xi/metamask-installation.md)

## Before you start

* Have the wallet address that will deploy the contract and the factory parameters ready (use whatever the page asks for).
* Decide on the address prefix or suffix you want.
* The scan runs locally and is free.

## Steps

### 1. Open the tool and connect your wallet

Open the [vanity contract address tool](https://gtokentool.com/tool/vanity?chainId=56), connect your wallet and check the network.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 2. Set the prefix or suffix and start the scan

Enter the prefix or suffix you want and start the scan. It runs locally and costs nothing.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. Copy the bytecode and deploy

Once you get an address you like, copy the bytecode the page gives you and use it in the deploy tool. Deploying still costs gas.

## Results and notes

* The tool scans CREATE2 salts to produce a contract address with your prefix or suffix. Only the address changes; the contract logic stays the same.
* The scan runs locally with no platform fee. Longer conditions take longer to find.
* When you find a match, put the salt / address back into the matching contract creation page and deploy.
* If the condition is too long to find, shorten the prefix/suffix or try a different set.

## FAQ

### Q: Does the vanity tool charge a fee?

**A:** No, it's free. It only uses your own compute.

### Q: Can I set both a prefix and a suffix?

**A:** Whatever the page offers. The longer the condition, the longer the scan.

### Q: How do I use the result?

**A:** Put the salt / address back into the matching contract creation page.

### Q: Will it always find a match?

**A:** Longer conditions are harder. If nothing turns up, shorten the prefix/suffix or change the condition.
