---
description: "How GTokenTool's 7 token types differ and which one to pick: standard, black hole dividend, marketing and liquidity, holder dividend, LP dividend, interest-bearing, NFT dividend"
---

# Token types (7)

You choose the type once, under **Select token type** on the create page. It defines the contract's trading mechanics and fee structure. Choosing wrong means deploying again, so check the table below against what you need first.

## Video tutorial

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Type | How it works | Best for | BSC fee | Things to know |
| --- | --- | --- | --- | --- |
| [Standard token](../evm/start/multi-chain-support.md) | No trading tax and no extra mechanics, so the contract stays clean | Projects that want a plain contract to run themselves | 0.05 BNB | Wallets, DEXes, and explorers all read it as a standard token |
| [Black hole dividend](black-hole-dividend-token.md) | Trading fees go to the black hole address and are burned, which turns them into holder dividend weight | Deflationary designs that feed trading volume back to holders | 0.01 BNB, plus 0.25% taken on each trade | Complex logic and higher gas per trade; avoid it on chains with expensive gas |
| [Marketing and liquidity](marketing-and-liquidity-token.md) | Trading tax goes to the marketing wallet and auto-buys back into liquidity | Projects with a long-term promotion budget that need a steady operating fund | 0.05 BNB | Buy and sell tax rates are set separately |
| [Holder dividend](holder-dividend-token.md) | Trading tax is paid out to holders in a major token, weighted by holdings | Community projects that reward long-term holding | 0.05 BNB | You can set a minimum payout and a minimum holding; gas runs higher |
| [Add pool (LP dividend)](add-pool-lp-dividend-token.md) | Trading tax is shared with LP holders by their share | Deeper pools and lower slippage | 0.05 BNB | Liquidity has to be added before there is any LP to pay |
| [Interest-bearing (compounding)](interest-bearing-compounding-token.md) | Holdings compound automatically and balances grow over time | Designs that reward holding instead of selling early | 0.05 BNB | Parameters can change until compounding starts, then they lock. Turning compounding off stops interest, and you can turn it back on later |
| [NFT dividend + LP dividend](nft-dividend-lp-dividend-token.md) | Trading tax goes to both NFT holders and LPs | Projects with an NFT community that want to tie the NFT to the token | 0.05 BNB | You need an NFT contract first, and you can adjust the NFT-to-LP dividend split |

The fees above are BSC prices for standard tokens. ETH, Base, and Arbitrum are 0.02 ETH, X Layer is 0.2 OKB, Core is 1 CORE. For other chains and other types, go by the create page; gas is extra. Which of the 7 types is actually available on a given chain also depends on the create page.

## How to choose: answer three questions first

1. **Do you need a trading tax?** If not, pick standard token: the contract is simpler and future tools are less restricted.
2. **Who gets the tax?** Holders get it with holder dividend; marketing gets it with marketing and liquidity; the pool gets it with LP dividend; a deflationary burn gets it with black hole dividend.
3. **Do you have other assets?** With an NFT community you can add NFT dividend on top. If you want balances to compound, pick interest-bearing.

## The tax is not a platform cut

The 0.25% that black hole dividend tokens take on each trade is enforced by the token contract and has nothing to do with the platform fee. The platform fee is charged once at deployment; for amounts, see [Service fees](../service-fees.md).

## FAQ

### Q: If I pick a taxed type, can I change the tax rate later

It depends on whether that type's contract exposes a way to change it, and the create page says which. Types without that entry lock the rate at deployment.

### Q: When do the parameters lock on a compounding token

You can change the allocation parameters until compounding starts. Once it starts they lock. Turning compounding off only stops interest; you can turn it back on later.

### Q: Can I create a standard token and a dividend token on the same chain

Yes. They are two separate deployments with two unrelated contracts, and each one pays the platform fee once.

### Q: How do type and chain combine

Types work the same on every EVM chain and the flow is identical. Pick the type on this page first, then choose your chain and entry point in [Create a token on each chain](biao-zhun-dai-bi/README.md).

