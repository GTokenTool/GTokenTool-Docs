---
description: No wallet needed. Enter a token address to check its authorities, metadata, holder concentration and liquidity pools for risk.
---

# Solana contract security analysis

The contract security analysis tool reads a Solana token's authorities, holder concentration, liquidity pools and basic details, and flags the risky parts. Treat it as a first pass before you buy or partner with a token; the key findings still need checking on-chain or at the project's official sources.

The feature is free and needs no wallet connection. Results are for reference only and are not investment advice.

## Before you start

1. The contract address of the token to analyze. Get it from the project's official channels and make sure you didn't mistype it before reading the results.
2. No wallet connection and no fee.

## Steps

### 1. Open the contract security analysis page and pick the right network

In the GTokenTool Solana tools, open **Contract security analysis** (labeled "contract security risk" in the token management menu on the right). Confirm the network in the top right corner is **Solana Mainnet** (mainnet). The feature works without a wallet.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>The contract audit page with Solana Mainnet selected</p></figcaption></figure>

### 2. Enter the token address and click analyze

Paste the contract address of the token you want to check into the **Token address** field and click **Analyze**.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Paste the token address and click Analysis</p></figcaption></figure>

### 3. Review the basic details and the risk analysis

When the analysis finishes, the page shows the following in order:

**Basic info**: token name, ticker, contract address and total supply, plus the chain it sits on, decimals, token standard (SPL Token 2022, for example), creator address and description. Check first that the name, ticker, supply, decimals and token program type match the official details. A matching icon alone doesn't prove it's the same token.

**Risk analysis**: the top right totals how many checks came back **Safe** and how many **At risk**; below that, each check gets its own verdict, marked safe or risky:

* **Contract open source**: the token program is deployed on-chain, so the contract itself can't be modified after launch.
* **Mint authority**: while this authority is still active, the creator can mint more tokens at any time.
* **Freeze authority**: while it's still active, the creator can freeze any holder account.
* **Metadata mutable**: while the metadata can still be changed, the name, ticker or icon may be edited later.
* **Top 10 holder share**: the combined share held by the top 10 addresses. A high share means concentration, and a large holder selling can dump on the price.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Overview and Risk Analysis, each check marked Safe or Unsafe</p></figcaption></figure>

### 4. Review the liquidity pools and holder distribution

Keep scrolling down:

**Liquidity pools**: lists the token's liquidity pools and their amounts. With no pools, it shows "no data available".

**Holder distribution**: shows the number of holder addresses, the top 10 share, and the rank, address, share and balance of each of the top 10 holders.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Liquidity Pools and the Holders list</p></figcaption></figure>

## How to read the results

* While the mint, freeze and metadata authorities are still active, holders can still change the supply, freeze accounts or edit the metadata. The page says as much: tokens that can mint more or change their fee rate carry more risk. Set the sell fee to 99%, for example, and the token becomes a honeypot nobody can sell out of; minting can produce the same outcome.
* The higher the top 10 share, the more concentrated the supply, and the harder a whale's sell-off hits the price.
* This tool is a first pass only. Results are for reference and are not investment advice. Verify the key findings with a block explorer or the project's official sources.

## FAQ

### Q: Do I need to connect a wallet for contract security analysis?

**A:** No. Enter the token address and run the analysis.

### Q: Does contract security analysis cost anything?

**A:** It's free; the page lists the service fee as "free".

### Q: If the analysis says safe, can I buy without worrying?

**A:** No. The results are a first-round risk check only and are not investment advice. The key findings still need verifying on-chain or at official sources.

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
