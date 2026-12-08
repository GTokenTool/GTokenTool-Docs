---
description: Phân tích bảo mật hợp đồng token.
icon: shield-check
---

# Phân tích bảo mật hợp đồng Solana

The contract security analysis tool reads a Solana token’s authorities, holder concentration, liquidity pools, and basic metadata, then flags risk items. Use it as a first-pass check before you buy or partner; always verify critical findings on-chain or with the project’s official sources.

This feature is free and does not require a connected wallet. Results are for reference only and are not investment advice.

## Before you start

1. The token mint address you want to analyze. Get it from an official project channel and double-check it before you trust the report.
2. No wallet connection and no fee.

## Các bước

### 1. Open Contract Security Analysis and select the right network

In GTokenTool Solana tools, open **Contract security analysis** (listed as **Contract security risk** in the token-management menu on the right). Confirm the network in the top-right corner is **Solana Mainnet**. You can use this tool without connecting a wallet.

### 2. Enter the token address and click Analyze

Paste the mint address into **Token address**, then click **Analyze**.

### 3. Review basic info and risk analysis

When the report loads, the page shows:

**Basic info**: name, symbol, mint address, total supply, chain, decimals, token mode (for example SPL Token 2022), creator address, and description. First confirm that name, symbol, supply, decimals, and program type match official information. A matching logo alone does not prove it is the same token.

**Risk analysis**: the top-right summary counts items marked **Safe** and **At risk**. Below that, each check is labeled Safe or At risk:

* **Contract open source**: the token program is deployed on-chain and cannot be altered after issuance.
* **Mint authority**: if still active, the creator can mint more tokens at any time.
* **Freeze authority**: if still active, the creator can freeze any holder account.
* **Mutable metadata**: if metadata can still change, name, symbol, or logo may be updated later.
* **Top-10 holder share**: combined share of the top 10 holder addresses. A high share means concentration risk and easier dump pressure.

### 4. Review liquidity pools and holder distribution

Scroll further for:

**Liquidity pools**: lists pools for this token and their counts. Shows **No data** when none are found.

**Holder distribution**: holder address count, top-10 share, and a ranked table of the top 10 addresses with share and balance.

## How to read the results

* If mint, freeze, or metadata authorities are still active, holders can still change supply, freeze accounts, or edit metadata. The page also warns that mintable tokens or tokens with editable fee rates are higher risk — for example, raising the sell fee to 99% can create a honeypot, and unlimited minting can do the same.
* The higher the top-10 holder share, the more concentrated the supply and the larger the impact of a whale sell-off.
* This tool is a first-pass screen only. It is not investment advice. Verify critical findings on a block explorer or official sources.

## FAQ

### Q: Do I need to connect a wallet?

**A:** No. Paste the token address to analyze.

### Q: Is there a fee?

**A:** No. The page shows the service fee as free.

### Q: If the report says Safe, is it OK to buy?

**A:** No. The report is only a first-pass risk check, not investment advice. Still verify on-chain or with official sources.

## Connect with GTokenTool <a href="#connect-gtokentool" id="connect-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow the latest updates](https://x.com/gtokentool)
* **Official docs**: [Browse the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

<figure><img src="../../.gitbook/assets/vi-LlCZJkgXoyPH1LfETxDA-image.png" alt=""><figcaption><p>选择正确网络</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-HBu0ZGgKlYkPCPsZ84wy-image.png" alt=""><figcaption><p>输入代币，点击分析</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-bLU0LcSVen0BuvOmN62x-image.png" alt=""><figcaption><p>基本信息与风险分析</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-XuihcAQXAieA62aetTFs-image.png" alt=""><figcaption><p>流动性池与持币分布</p></figcaption></figure>

## Kết nối GTokenTool

* **Telegram**: [Tham gia nhóm](https://t.me/gtokentool)
* **Twitter (X)**: [Theo dõi](https://x.com/gtokentool)
* **Tài liệu**: [docs.gtokentool.com](https://docs.gtokentool.com/)
* **YouTube**: [Kênh GTokenTool](https://www.youtube.com/@GTokenTool)

> **Tuyên bố rủi ro**
>
> Thông tin chỉ mang tính tham khảo. GTokenTool không khuyến nghị hay bảo đảm bất kỳ tài sản nào. Giá biến động mạnh — hãy đầu tư thận trọng.
