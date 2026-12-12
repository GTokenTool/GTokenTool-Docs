---
description: Paste a contract address and ABI to read or write any method, once or on repeat.
---

# Contract interaction tool: paste an ABI to read or write any contract

**[Open the tool](https://www.gtokentool.com/en/tool/call?chainId=56)** <!-- tool-cta -->

Paste the contract address and ABI and the page lists every readable and writable method from that ABI. Read methods take their arguments and return straight away, with no signature. Write methods can be run a set number of times with a set interval: fill 1 for a single call, or N to repeat the call N times in order.

## Before you start

1. Open the contract interaction tool: [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56) and switch the top bar to the network the contract is on.
2. Have the contract address and the **ABI in JSON format** ready. You can copy the whole block from the Contract tab of a block explorer; don't edit the formatting by hand.
3. Read methods need no wallet. Write methods need either a connected wallet (confirm each transaction) or a local private key (no per-transaction confirmation), plus enough native coin to cover gas.

## Steps

### 1. Enter the contract address and ABI, then parse

In the **Contract and ABI** card, enter the address and paste the ABI, then click `Parse ABI`. On success the line below shows `X read methods · Y write methods`. Parsed contracts are saved in this browser's **Saved contracts** dropdown, ready to pick next time.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>Paste an ABI to see how many read and write methods it has</p></figcaption></figure>

### 2. Pick the method to call

The **Choose a method** card splits methods into read-only and write groups, and each button carries the full signature, for example `balanceOf(address)` or `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Read-only and write methods listed in two groups</p></figcaption></figure>

### 3. Fill in the arguments and read

After you select a read method, fill the arguments in the fields shown (separate array items with commas) and click `Read`. The results land in the **Results** card: `1 calls: 1 succeeded · 0 failed`, followed by the run number, status and return value.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>balanceOf returns the raw uint256 value</p></figcaption></figure>

Return values are the raw on-chain numbers, with no decimal scaling. For an ERC-20 balance, divide by `10^decimals` yourself; the number in the screenshot needs dividing by 10^18 to get the token amount.

### 4. Write methods: set the run count and interval

Selecting a write method adds a **How to call it** card. `Number of calls` takes 1 for a single call, up to 50. An interval of 0 in `Interval between rounds (ms)` starts the next run as soon as the previous one finishes; the maximum is 60000 ms. Pick one signing method: `Connected wallet (confirm each transaction)` or `Local private key (no per-transaction confirmation)`.

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Write methods let you set the run count, interval and signing method</p></figcaption></figure>

Before writing, click `Static call (costs no gas)` to run it once and get either the return value or the exact reason it fails. When it looks right, click `Send transaction`, or `Send N transactions` when the count is above 1. Clicking `Stop` partway through a loop only affects the remaining runs; transactions already sent can't be recalled.

## Results and notes

* Each run waits for the previous receipt before the next one goes out, so the order matches the chain. A failed run stops the loop by default; tick **Keep going after a failed round** to push through the whole count.
* The run count caps at 50 and the interval at 60000 ms; values outside those ranges are blocked when you click the button.
* The private key signs in this page's memory only. It isn't uploaded or written to local storage, and a refresh clears it. If you're running a loop, use a throwaway wallet funded just for this job.
* For `payable` methods, `Native coin per run` is sent with every transaction, so run count × amount comes out of your balance.
* Read methods always run once. They have no count or interval settings and cost no gas.

## FAQ

### Q: Can I call a contract that isn't open source or verified?

**A:** Yes. The tool works from the ABI alone and doesn't require a verified contract. If the ABI doesn't match the contract's real methods, the call fails.

### Q: Why is the result one long number?

**A:** That's the raw `uint256`. Balances and total supply like this need scaling by the token's decimals (18 is common) before they read as a human-sized amount.

### Q: Do 50 runs go out at the same time?

**A:** No. Each run waits for the previous receipt and they execute in nonce order; the interval controls the wait between runs.

### Q: Is my private key uploaded if I enter it?

**A:** No. It signs locally in the browser, never uploaded and never written to disk, and it's gone when you refresh or close the page. Don't use a wallet holding large balances.

## Connect with GTokenTool

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
