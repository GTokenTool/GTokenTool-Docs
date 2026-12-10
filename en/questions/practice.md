---
description: "From opening the creation page to a successful deploy: connecting a wallet, filling in the fields, and confirming fees"
---

# Creating a token

From opening the creation page to a successful deploy: connecting a wallet, filling in the fields, and confirming fees. For step-by-step instructions, see the guide for each tool.

## Related guides

- [Standard token](../chuang-jian-dai-bi/standard-token.md)
- [Comparing token types](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Service fees](../fu-wu-fei-yong.md)

This section covers the technical side of creating a token, from choosing a chain to deploying the token, explained in plain language. The key questions:

### 1. Basic parameters

* **Name:** the token's name, like Bitcoin. It can be in English, or any other language, or a mix.
* **Symbol:** the token's ticker, like BTC or ETH. Same rules on language.
* **Total supply:** the maximum number of tokens. A range of 1 billion to 10 billion is a good place to start. (The supply arrives in one go; it can't be released in batches or mined.)
* **Decimals:** the smallest unit the token can be split into. Leave the default.
* **Logo:** some chains let you upload one, such as Solana; others don't, such as BSC. Even after you upload one, it doesn't mean it will be displayed.

### 2. Advanced features explained

* **Mint more:** you can mint extra tokens whenever you want, so supply has no cap.
* **Blocklist:** once an address is on the blocklist, it can't transfer out or sell the token.
* **Allowlist:** once an address is on the allowlist, it is exempt from rules such as the tax rate and holding limits.
* **Burn fee:** a set share of each trade is sent to the black hole address, which acts as a deflation mechanism.
* **Marketing fee:** a set share of each trade goes automatically to the marketing wallet for the team's other promotion spend.
* **Auto-liquidity fee:** a set share of each trade is added to the pool automatically, so trading always has liquidity.
* **Holder dividend fee:** a set share of each trade buys the reward token and sends it to holders.
* **LP dividend fee:** a set share of each trade buys the reward token and sends it to LP holders.
* **Max wallet:** the most one address can hold, which stops a whale from taking over the token.
* **Referral rebates:** an airdrop can link a referrer and a referee; when the referee trades, the referrer earns a rebate. Rebates can go up to 3 levels deep, and the referral tax is set in %.
* **Manual trading switch:** after you create the pool, you have to turn this on before the token can trade; until then it can't.
* **Increase holder addresses:** on each trade, the smallest unit of the token is airdropped to random addresses to grow the holder count, capped at 10.
* **Bot killer:** when trading opens, addresses that buy within a very short window are treated as bots and blocked, so bots can't rush the token.
* **Standard token:** no features, no tax, no authorities. A plain token that scans all green.
* **Holder dividends:** hold the token and you earn dividends in another token, such as USDT or BNB.
* **Marketing + auto-liquidity token:** a tax automatically adds liquidity so the pool never runs dry, and a marketing tax generates extra revenue for the team.
* **LP dividend token:** addresses that add liquidity and become LPs earn extra rewards, usually in USDT, BNB, or similar.
* **Compounding token:** holders watch their balance grow automatically. The other reward types are funded by trading; compounding is funded by minting.
* **NFT dividends + LP dividends:** the reward token must have a pool against the pair you choose, or match the base token in the pool; a USDT pool pays USDT, a BNB pool pays WBNB.
* **Black hole dividends:** send tokens to the black hole address to burn them, and you qualify for dividends.
* **ERC-314:** a token contract that can trade without going through a swap.
* **Runes:** send BNB or ETH to the presale address to mint, which is how a project raises funds before it starts.
* **Pool burn:** the pool burns a share of the tokens at intervals, so with the other side of the pool (USDT or BNB) unchanged, the price rises on its own.
* **LP staking:** add liquidity to become an LP and you earn staking rewards.

### 3. Feature differences by chain

* **EVM chains (BSC, ETH, Base, X Layer, and others)**\* Strengths: the widest feature set, suited to complex contract logic;
* Weaknesses: higher cost and more complexity to manage;
* Special rules: logos are usually not shown.
* **Solana**\* Strengths: high activity; you can set a logo; stable-price tokens are supported;
* Weaknesses: simple feature set, three mechanisms only: standard, tax token (Token2022), and holder dividends;
* Special rules: blocklist, mint more, and token metadata updates are available.
* **Sui**\* Strengths: you can set a logo; stable-price tokens are supported;
* Weaknesses: one token type only, and no tax rate;
* Special rules: blocklist, mint more, and token metadata updates are available.
* **TRON**\* Strengths: you can set and edit the logo and description;
* Weaknesses: creating a token is expensive, and features are limited to standard tokens and pure tax tokens for now;
* Special rules: tokens named after a website, copycat tokens, and tokens with Chinese names are easily blocked.
* **TON**\* Strengths: logos are supported;
* Weaknesses: only one token type;
* Special rules: you can mint more and update token metadata.
