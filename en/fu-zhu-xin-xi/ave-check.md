---
---

# How do I get the Ave check fully green?

A fully green Ave check means the safety page on Ave flags no risks: every item is marked green, as in the screenshot below.

<figure><img src="../.gitbook/assets/Snipaste_2026-01-24_14-22-17.png" alt=""><figcaption><p>A fully green Ave check</p></figcaption></figure>

## How do I get the Ave check fully green?

### 1. Standard contracts come out green automatically <a href="#id-1-biao-zhun-he-yue-zi-dong-quan-l" id="id-1-biao-zhun-he-yue-zi-dong-quan-l"></a>

A standard contract created with GTokenTool passes the Ave check with no flags. Create one here: [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)

### 2. How do I get a dividend contract green? <a href="#id-2-fen-hong-he-yue-ru-he-quanl" id="id-2-fen-hong-he-yue-ru-he-quanl"></a>

A dividend contract may raise allowlist, blocklist, and similar flags in the Ave check, which is expected. Once you are sure the tax rates don't need changing, **renounce the contract ownership**, then ask a volunteer in the Ave Telegram group for a re-check and the report turns fully green.

* Ave Telegram group: [https://t.me/ave\_community\_zh](https://t.me/ave_community_zh)
* What to say: Hi admin, this is the contract address (your contract). Ownership has been renounced. Please re-check it. Thanks.

If the admins ignore you, that means paying for an audit. Ave adds an "audit completed" badge to the result, and audited tokens come out fully green by default. It costs money, around 100U.

<figure><img src="../.gitbook/assets/Snipaste_2026-01-26_16-32-26.png" alt=""><figcaption></figcaption></figure>

### 3. Why does the buy tax show 100%?

If you turned on manual trading start when creating the contract, the buy tax reads 100% until you open trading, because nobody else can buy. After you open trading, make a few buys from a non-allowlisted address **(not the owner address and not the marketing address)** to show that anyone can buy. Once Ave sees those trades, it lowers the reported buy tax on its own.

### 4. Why is the sell tax inaccurate? <a href="#id-4-mai-chu-shuilwei-shen-me-bu-zhun-que" id="id-4-mai-chu-shuilwei-shen-me-bu-zhun-que"></a>

On some dividend contracts, Ave reports a sell tax higher than what you actually set. The cause is that a sell also pays out dividends, which pushes the effective tax up; because Ave reads actual sells, the number it shows swings around and keeps changing. There are two ways to fix it:

1. Make a few more sells from a non-allowlisted address and Ave lowers the reported sell tax on its own.

2. Ask a support volunteer in the Ave Telegram group. After a re-check they set a fixed rate that no longer moves.

3. When you submit a logo to Ave, you can fill in the tax rate there, and once it is in, the number is fixed.

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
