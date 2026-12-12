---
description: Pool types, authorities, and the difference between a bonding-curve launch and a standard token creation - the things to sort out before you create a Solana token or add liquidity.
---

# Solana basics for beginners

**[Open the tool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool)** <!-- tool-cta -->

Before you create a Solana token or set up liquidity, get clear on pool types, what each authority does, and how a bonding-curve launch differs from creating a token. It saves you a lot of avoidable mistakes.

## Before you start

1. A wallet installed (see the [Phantom installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. A small amount of SOL in the wallet for network fees and tool service fees.
3. A clear decision: standard token creation with your own pool, or a bonding-curve route such as Pump.

## Key details

### Common pool types (in Raydium terms)

* **AMM / AMM V4 (often called a V2 standard pool):** tied to an OpenBook market; choosing AMM V4 in GTokenTool CreatePool creates the market for you. The traditional path has weak Token-2022 support.
* **CPMM:** a newer constant-product pool that generally does **not** need a self-built OpenBook market, so it works better with Token-2022.
* **CLMM:** concentrated liquidity (similar in spirit to Uniswap V3). You set a price range, the parameters are more involved, and you can run a steadier market-making range.

On GTokenTool these all live under [CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool).

### What each authority does

* **Renounce update authority:** you can no longer change metadata such as the name or logo.
* **Renounce freeze authority:** you can no longer freeze holders' token accounts; many DEXs require the freeze authority to be renounced before you can create a pool.
* **Renounce mint authority:** no new tokens can be minted, so the total supply is fixed.

Renouncing is usually **irreversible**, so plan it before you create the token.

### Bonding curve vs creating a token

| Type             | Liquidity pool                                                                                                                                    | Token ownership            | Control      |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | -------- |
| Bonding-curve launch (Pump-style) | Usually handled by the protocol curve or the internal market mechanism                                                                                       | The team may not hold the whole circulating supply at the start | Heavily constrained by the mechanism |
| Token creation (SPL)      | You [CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool) yourself | Tokens normally land in your wallet first      | More control over authorities and the pool |

### Do I have to deposit the whole supply when creating a pool?

No. The first deposit can be a fraction of the total supply, and how much you keep in reserve is up to you (stay within your wallet balance and the total supply).

### Can the pool be bought down to zero?

With a constant-product pool, the token balance shrinks and the price rises as people buy, so it approaches zero in theory but never gets fully bought out. **Do not** send tokens straight to the pool address as a top-up; a misplaced transfer can cost you funds.

### Whose wallet do buyers' funds go to?

Buy funds go into the **pool reserves**, not automatically to the team's address. To cash out through liquidity, the team has to [remove liquidity](../liquidity-management/remove-liquidity-on-solana.md) following the rules (only where there is LP and it has not been burned or locked).

## FAQ

### Q: How do I stop people from pulling the liquidity?

**A:** You can [burn the liquidity](../liquidity-management/burn-liquidity-on-solana.md) or [lock the LP](../lock/create-a-lock.md). They are not the same thing: burning gives up the position permanently, while a lock means it cannot be touched before the unlock date.

## Connect with GTokenTool

* **Telegram community:** [Join the official group](https://t.me/gtokentool)
* **Twitter (X):** [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs:** [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code:** [Visit the GitHub repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials:** [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool may change, update, or withdraw this notice at any time at its sole discretion and for any reason, without prior notice.
>
> The information above is for reference only. GTokenTool does not recommend or guarantee any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries substantial risk. **Invest with caution.**
