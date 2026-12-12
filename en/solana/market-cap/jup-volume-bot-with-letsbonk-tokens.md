---
description: Use Bonk in DEX selection on the Volume page. There is no separate Letsbonk interface today.
hidden: true
---

# Letsbonk token on the Jup volume page

**[Open the tool](https://sol.gtokentool.com/en/market/jupMarket)** <!-- tool-cta -->

If the token you want to trade sits on Bonk, you still use the same **Volume** page. Just pick **Bonk** in **DEX selection**. The live dropdown has no Letsbonk or LetsBonk entry, and there is no separate Letsbonk interface.

For the full walkthrough (picking the token pair, importing wallets, the four modes, fees, and the run log), see [Volume bot tutorial](jup-volume-bot.md). This guide only covers how to select Bonk.

## Video demo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Before you start

1. A computer or a phone with a Solana wallet installed ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The target token address, and the wallets that will trade. Make sure the token's pool is on Bonk.
3. Fees match the other volume options: 0.001 SOL platform service fee per wallet transaction, 0.0001 SOL on a membership; network fees, priority fees, venue fees, and slippage are on top.
4. The page must stay open while it runs.

## Steps

### 1. Open the Volume page

Open [https://sol.gtokentool.com/en/market/jupMarket](https://sol.gtokentool.com/en/market/jupMarket). The left nav says Volume and the default DEX is PumpFun AMM. You can also start from the [Raydium entry](raydium-volume-bot.md). Click **Connect** in the top right and confirm the network is **Solana Mainnet**. All screenshots in this guide show the page before a wallet is connected.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Volume page in English with Volume in the left nav and pump.fun AMM as the default DEX"><figcaption><p>The <strong>Volume</strong> page opens with pump.fun AMM as the default DEX. This is the only page for Bonk trading, not a separate Letsbonk interface</p></figcaption></figure>

### 2. Pick Bonk in DEX selection

Open **DEX selection** in **Token pair**. The dropdown holds 11 items, including **Bonk** and no Letsbonk or LetsBonk. The full list is: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

Once Bonk is selected, pick the target and base token, click **Import wallet** in **Wallet list**, and set up pump, dump, volume, or anti-MEV volume. These steps match the main tutorial and are not repeated here.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Bonk visible in the DEX selection menu"><figcaption><p>Pick <strong>Bonk</strong> in <strong>DEX selection</strong>. The menu reads Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, and there is no entry called Letsbonk</p></figcaption></figure>

### 3. Start with the usual volume steps

Check your parameters, then click **Start** in **Run log** and keep the page open. For the pump example see [Volume bot tutorial](jup-volume-bot.md), for anti-MEV volume see [Anti-MEV volume tutorial](anti-mev-volume.md), and for dump with multi-threading see [Multi-threaded rapid dump tutorial](multi-threaded-rapid-dump.md).

## Results and notes

* Bonk is just one option in **DEX selection** on the same page, not a separate Letsbonk product or another interface.
* Each wallet transaction costs a 0.001 SOL platform service fee, or 0.0001 SOL on a membership; network fees, priority fees, venue fees, and slippage are on top.
* If the token has several pools, pick the matching DEX. Picking the wrong venue can make trades fail or cost you money.
* The page must stay open while it runs. Every trade is a real on-chain transaction.

## FAQ

### Q: Is there still a DEX called Letsbonk?

**A:** The name in the **DEX selection** dropdown is **Bonk**; there is no Letsbonk or LetsBonk. Pick by the menu labels.

### Q: Do the modes and fees change once I pick Bonk?

**A:** There is no separate set of parameters. The four modes, wallet list, run log, and fees are the same as for any other DEX option; see [Volume bot tutorial](jup-volume-bot.md).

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
