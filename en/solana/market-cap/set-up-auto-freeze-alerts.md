---
description: Send auto-freeze alerts to a Telegram group.
---

# Set up auto-freeze alerts

**[Open the tool](https://sol.gtokentool.com/en/market/autoFreeze)** <!-- tool-cta -->

Auto-freeze can post what it catches to a Telegram group you choose, so you can confirm before acting on it, and it can run alongside auto-freeze itself. To use this, first get the group ID, add the alert bot to the group, then go back to the auto-freeze page, turn on notifications, and enter the group ID.

## Before you start

1. A working Telegram account, and a group to receive the alerts (use a test group first).
2. The group ID. A bot can fetch it for you; see the steps below. For supergroups the ID usually starts with `-100`.
3. The auto-freeze page open and ready for the group ID. Setup: see [Solana auto-freeze tutorial](solana-auto-freeze.md).

## Steps

### 1. Get the Telegram group ID

Add <mark style="color:purple;">@raw\_data\_bot</mark> to the group and send `/start`. It replies with the full group details, including the group ID. Note the ID down, since you will enter it on the auto-freeze page.

Example (the digits are placeholders; use your own group ID):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` is the value you need. For a supergroup it usually starts with `-100`.

### 2. Add the auto-freeze alert bot

In the same group, add <mark style="color:purple;">@OfflineTxBot</mark>. After that, you still need to turn on **Telegram notifications** on the auto-freeze page and enter the group ID before alerts start.

### 3. Turn on notifications on the auto-freeze page and enter the group ID

Open the auto-freeze page: [https://sol.gtokentool.com/en/market/autoFreeze](https://sol.gtokentool.com/en/market/autoFreeze)

In **Monitor settings**, open **Advanced settings** (optional, collapsed by default). On this page **Telegram notifications** is off by default, so switch it on, then enter the group ID you copied in **Group ID**; the placeholder reads "Enter your Telegram group ID".

<figure><img src="../../.gitbook/assets/en-solal-af-telegram.png" alt="Turn on Telegram alerts and enter the group ID"><figcaption><p>Telegram alerts is off by default on the Auto Freeze page; switch it on and enter the group ID</p></figcaption></figure>

Auto-freeze and Telegram alerts are two separate switches: you can send alerts only, run auto-freeze only, or turn on both. Once it is set up, keep the page open. The screenshot below shows an older alert format; it is only there to show the message structure and is not the result of these steps.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Example Telegram auto-freeze alert"><figcaption><p>Example Telegram alert format (not the result of these steps)</p></figcaption></figure>

## Results and notes

* A wrong group ID, a missing <mark style="color:purple;">@OfflineTxBot</mark>, or **Telegram notifications** left off all mean no messages arrive.
* Telegram notifications is off by default on the auto-freeze page, unlike the copy-sell page where it is on, so switch it on before entering the group ID.
* Keep the auto-freeze page open while it runs, otherwise monitoring and alerts may stop.
* Do not post your real personal ID or group ID in public.

## FAQ

### Q: Why am I still not getting alerts?

**A:** Check these in order: <mark style="color:purple;">@OfflineTxBot</mark> has been added to the group; **Advanced settings** is open on the auto-freeze page, **Telegram notifications** is on, and the group ID is correct; monitoring has started and the page is still open.

### Q: Can I use Telegram notifications without turning on auto-freeze?

**A:** Yes. The page notes that auto-freeze and Telegram alerts are two separate switches, so you can send alerts only or turn on both.

### Q: Where do I enter the group ID on the auto-freeze page?

**A:** On the page covered by [Solana auto-freeze tutorial](solana-auto-freeze.md), open **Advanced settings** and use **Telegram notifications** and **Group ID**.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
