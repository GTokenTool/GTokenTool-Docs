# Rent energy on TRON

**[Open the tool](https://tron.gtokentool.com/energy)** <!-- tool-cta -->

GTokenTool's energy rental tool buys TRON energy by the hour: pick an amount and a duration, pay from your wallet, and the energy is delegated to the paying address in about **6 seconds**. A TRC-20 transfer uses roughly 32,000 energy, and renting energy usually costs less than burning TRX for it.

A single order starts at **65,000** energy and goes up to **2,000,000,000**. Durations are 15 minutes, 1 hour, 3 hours, and 1 day. Pricing follows the market, capped at **100 sun / energy**; when the market goes above the cap, the order stops.

## Before you start

1. TronLink, or any browser wallet that injects a TRON provider.
2. Enough TRX in the wallet to cover the rental and the network fee. The energy is delegated to the address that pays.
3. A rough idea of how much energy you need: an ordinary TRC-20 transfer takes about 32,000 energy, and the smallest order is 65,000.
4. Network set to Mainnet.

## Steps

### 1. Open the energy rental page

Open [https://tron.gtokentool.com/energy](https://tron.gtokentool.com/energy).

The page shows the current market price of energy, the minimum and maximum order size, and the durations on offer.

<figure><img src="../.gitbook/assets/en-tron2-energy-form.png" alt="Energy rental order"><figcaption><p>Payment goes to, rental period and energy amount</p></figcaption></figure>

### 2. Connect your wallet

Click **Connect wallet** in the top right and approve TronLink. The energy is delegated to the wallet that pays; **Payment recipient** on the page shows the market's collection address and is not something you fill in.

### 3. Enter the amount of energy

Enter the energy you need under **Amount**. One order covers 65,000-2,000,000,000. Shortcut buttons add 65,000, 100,000, or 1,000,000 energy.

### 4. Choose the duration

Durations are 15 minutes, 1 hour, 3 hours, and 1 day. A longer rental only costs slightly more, so pick what matches how long you need the energy.

### 5. Check the quote

Once the form is filled in, the right side shows the order details, the amount due, and an estimated number of transfers. The quote is based on a fixed price; the market rate at the moment you order decides the final price, and the 100 sun / energy cap protects you.

For example, 100,000 energy for 1 hour is quoted at about **8.75 TRX**, enough for an estimated 3 ordinary TRC-20 transfers.

<figure><img src="../.gitbook/assets/en-tron2-energy-quote.png" alt="Energy quote"><figcaption><p>Order details, amount due and estimated transfers</p></figcaption></figure>

### 6. Pay and wait for delivery

Click **Pay now** and confirm the transaction in your wallet. Energy usually arrives about 6 seconds after payment; the page polls for up to 90 seconds. Once it lands you can send your transactions.

{% hint style="info" %}
Energy is usage bought for a fixed period. It expires when the period ends, with no TRX to stake and no unstaking wait.
{% endhint %}

## Results and notes

* Energy is bought at market price, 65,000 minimum per order, capped at 100 sun / energy.
* An order is only created if it can fill at the quoted price; partial fills are not accepted, and a failed rental costs nothing.
* Energy is delegated to the wallet that paid and usually arrives in about 6 seconds.
* A TRC-20 transfer consumes energy; bandwidth only covers the size of the transaction. Keep a little TRX in the wallet anyway.
* Energy expires when the rental ends. Place a new order when you need more.

## FAQ

### Q: Am I charged if the rental fails?

**A:** No. An order is only created when it can fill, partial fills are not accepted, and a rental that never fills costs nothing.

### Q: Do I need to stake TRX to rent energy?

**A:** No. You buy energy for a fixed period and it expires when the period ends. There is no staking and no unstaking wait.

### Q: Why is the minimum 65,000?

**A:** The market rejects orders of 64,000 and below, so the tool starts at 65,000 rather than submit an order that is bound to fail.

### Q: How long does delivery take?

**A:** Usually about 6 seconds. The page polls for up to 90 seconds and tells you when the energy has arrived.

### Q: Do I need energy or bandwidth?

**A:** A TRC-20 transfer consumes energy; bandwidth only covers the size of the transaction. If either runs short the transaction fails, so keep a little TRX in the wallet.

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
