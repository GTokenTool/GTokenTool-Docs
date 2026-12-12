---
description: Send copy-sell bot results to a Telegram group.
---

# Set up copy-sell alerts

**[Open the tool](https://sol.gtokentool.com/en/market/followUpSell)** <!-- tool-cta -->

The copy-sell bot can post the buy orders it catches, and the sell results, to a Telegram group you choose. To use this, first get the group ID, add the alert bot to the group, then go back to the copy-sell page and enter the group ID.

## Before you start

1. A working Telegram account, and a group to receive the alerts (use a test group first).
2. The group ID. A bot can fetch it for you; see the steps below. For supergroups the ID usually starts with `-100`.
3. The copy-sell bot page open and ready for the group ID. Setup: see [Solana copy-sell bot tutorial](solana-copy-sell-bot.md).

## Steps

### 1. Get the Telegram group ID

Add <mark style="color:purple;">@raw\_data\_bot</mark> to the group and send `/start`. It replies with the full group details, including the group ID. Note the ID down, since you will enter it on the copy-sell page.

Example (the digits are placeholders; use your own group ID):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` is the value you need. For a supergroup it usually starts with `-100`.

### 2. Add the copy-sell alert bot

In the same group, add <mark style="color:purple;">@hdjfnmdbot</mark>. After that, you still need to enable notifications on the copy-sell page and enter the group ID before alerts start.

### 3. Enter the group ID on the copy-sell page

Open the copy-sell bot page: [https://sol.gtokentool.com/en/market/followUpSell](https://sol.gtokentool.com/en/market/followUpSell)

Under **Sell rules** you will find **Notifications and infrastructure**. It is optional; monitoring works fine without it. **Telegram notifications** is on by default on the copy-sell page. Enter the group ID you copied in **Group ID**; the placeholder reads "Enter your Telegram group ID".

<figure><img src="../../.gitbook/assets/en-solal-cs-telegram.png" alt="Telegram alerts and Group ID under Notifications and infrastructure"><figcaption><p>Switch on Telegram alerts under Notifications and infrastructure, then enter your group ID</p></figcaption></figure>

Once it is filled in, start monitoring and keep the page open. If the setup is correct, sell messages show up in the group. The screenshot below shows an older alert format; it is only there to show the message structure and is not the result of these steps.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Example Telegram sell message"><figcaption><p>Example Telegram alert format (not the result of these steps)</p></figcaption></figure>

## Results and notes

* A wrong group ID, a missing <mark style="color:purple;">@hdjfnmdbot</mark>, or **Telegram notifications** left off all mean no messages arrive.
* **Notifications and infrastructure** is optional: you can monitor without a group ID, you just get no Telegram alerts.
* Keep the copy-sell page open while it runs, otherwise monitoring and alerts may stop.
* Do not post your real personal ID or group ID in public.

## FAQ

### Q: Why am I still not getting alerts?

**A:** Check these in order: <mark style="color:purple;">@hdjfnmdbot</mark> has been added to the group; **Telegram notifications** is on and the group ID is correct; monitoring has started and the page is still open.

### Q: Can I copy-sell without a group ID?

**A:** Yes. The page says it is optional and that monitoring works without it. The group ID only controls whether alerts go to Telegram.

### Q: Where do I enter the group ID on the copy-sell page?

**A:** On the page covered by [Solana copy-sell bot tutorial](solana-copy-sell-bot.md), open **Notifications and infrastructure** and use **Telegram notifications** and **Group ID**.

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
