---
description: 上 logo、加池、锁仓、市值运营，以及上线后常见问题
---

# 上币与流通

上 logo、加池、锁仓、市值运营，以及上线后常见问题。详细操作见各功能教程。

## 相关教程

- [流动性与建池](../evm/liquidity/README.md)
- [锁](../evm/lock/README.md)
- [市值机器人](../evm/market/README.md)

代币发行后需要流通才能产生价值，并非 “创建完成即结束”，后续的代币管理、交易支持、问题排查，直接决定项目能否顺畅运行 —— 这正是本部分的核心价值。

### 1. 发币后代币在什么地方？

* 所有代币会进入 “创建代币时连接的钱包地址”。

### 2. 为什么钱包里没有看到代币？

* 有些钱包不会直接显示代币，需要通过自定义添加代币的方式手动添加一下。

<figure><img src=".gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. 发币后如何才能开源？验证合约代码？

* 不同区块链对合约验证要求不同：
* EVM 系链（BSC、ETH、Base 等），默认开源，无需操作；
* X Layer 区块链需要您手动开源（[开源教程](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng)）；
* Solana 链、Sui、Ton 链暂时无需开源；
* 波场链 TRON 需要手动开源（[开源教程](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)）。

### 4. 发币后如何才能交易？

* 需要为代币创建一个流动性资金池，代币才能进行交易。不同区块链、不同交易平台，加池方式又有不同，可以详细阅读以下教程：
* [Solana 链 Raydium AMM 创建流动性（加池子）教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana 链 Raydium CPMM 创建流动性（加池子）教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana 链添加稳定币（CLMM）流动性教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana 链 PumpSwap 创建流动性并买入教程](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana 链 Meteora DLMM 创建流动性教程](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [币安链（BSC）创建流动性并100%提前买入教程](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Sui 链创建 Cetus 稳定池教程](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. 不加池子可以转账吗？

* 可以，代币间的转账功能并不依赖是否有资金池，随时都能转账。

### 6. 为什么代币检测到有高风险？

* 标准代币是不会有任何风险的。许多风控或托管平台基于合约权限、资金池规模、持币分布等多种规则判断风险，不同检测平台的检测逻辑不一样，复杂功能（如增发、黑名单）更容易被标记。例如，同一个代币，OKX 检测没问题，币安检测就有问题。所以，如果大家比较在意风险的话，建议直接创建**标准代币**就可以。

### 7. 为什么代币看不到头像 Logo?

* 不同钱包、区块链、平台的显示规则不同：
* **付费显示：**&#x90E8;分平台（如 Ave、TP 钱包）需付费才能显示；
* **自动显示：**&#x90E8;分平台（如 OKX 钱包）可能会默认显示 Solana 链头像；
* **手动上传：**&#x90E8;分区块链（如 BSC、ETH）需手动上传头像，并提供官网、社交媒体等资料审核；
* **数据接入：**&#x90E8;分平台（如 PancakeSwap、Trust 钱包）会接入 CMC、CG 数据。
* 上头像请找群管理员[@xuxugege](https://t.me/xuxugege)

<figure><img src=".gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. 为什么代币没有价格？

* 价格显示由平台决定：
* 支持显示：创建资金池并交易后，Ave、Dextool、GMGN 等平台可显示价格；OKX 钱包可能显示价格；
* 不支持显示：TP 钱包等平台需满足 “高交易热度、多持币人数、大资金池” 才可能显示，无统一标准。

### 9. 要为代币制作官网、白皮书吗？

* 建议制作（若资金、技术允许）。成熟的代币项目需包含：官网、白皮书、Telegram 交流群、推特账号、Medium 博客、Discord。
* 进阶建议：
* 联系审计公司获取代币审计报告；
* 申请 CMC（CoinMarketCap）收录；
* 申请 CG（CoinGecko）收录。

### 10. 我发的币，可以与线下的产业、公司或者 APP 结合起来吗？

* 具体得看结合的复杂度，总体来说不太可能。需要有专门的技术负责对接，同时代币本身也要合规才行。

### 11. 我发的币，可以在其他区块链使用吗？

* 从技术上来说，可以实现，但需要构建一个跨链桥。通过跨链桥将代币从一条链跨到多个区块链上。如果没有跨链桥支持，那是不行的。

### 12. 我发币后，没有钱加池子、上头像，可以先预售吗？

* 可以，预售本身就是用你的代币提前聚拢一部分资金，再通过这些资金去营销宣传代币。
* [符文预售](https://www.gtokentool.com/createInscription)、[IDO 私募预售](https://www.gtokentool.com/idov2?chainId=56)。

### 13. 谁可以创建资金池？

* 理论上，任何有代币的地址都可以创建，但一般来说是项目方自己创建。如果你启用了“手动开启交易”这个功能，那么除了项目方，别人无法创建。

### 14. **我创建了资金池之后，用户怎么交易呢？在哪里交易？**\* 一般来说，您在哪里创建的，用户去哪里交易。比如，BSC 链的可以在 PancakeSwap交易。ETH 链的可以在 Uniswap 交易。Solana 链的可以在 Raydium 交易等等。

### 15. **代币可以直接在OKX Web3钱包或者TP钱包的闪兑交易吗？**\* 不一定，钱包使用的是聚合 DEX，仅支持符合其要求的代币（例：TP 闪兑、Phantom 内置 Swap 对代币有明确要求）。如果您的代币无法在某些钱包交易，可以咨询一下钱包客服。

### 16. **创建资金池需要投入多少资金？有没有最低标准？**\* 首次创建流动性资金池时，并不存在一个全网统一的“最低门槛”——理论上你可以只放很少的钱。具体要放多少资金（如 USDT、BNB、ETH 等），完全取决于你的预算和项目目标，没有强制标准。

### 17. **那我投入的资金多或者少，有什么影响和区别吗？**\* 总的来说，投入的资金越多，可交易的代币数量就越多。

* 投入 100 USDT，用户单次可买 100\~200 USDT 的代币；
* 投入 10 USDT，用户单次仅可买 10 USDT 的代币。

### 18. 有没有一种方式，投入资金少，但用户可以买的多呢？

* 正常情况下，池子内需要有对等金额的 USDT，用户才能买入。但这种模式，在稳定池也可以实现。
* 如果是 Solana 区块链，可以通过[创建 CLMM 稳定池](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)的方式。只需通过“单币加池”的方式，添加您发行的土狗币，无需 USDT 这种价值币，也能让用户买入，这就实现了“小池子，大金额”的交易方式。

### 19. **创建资金池需要将代币加完吗？能不能预留？**\* 当然可以，假如您第一次创建流动性的时候，可以向流动性资金池内加入任意数量的代币（不能超过代币总量），无需全部进入流动性内。预留多少，完全凭自己的想法而定。

### 20. **池子里面的币会被买完吗？买完了怎么办？**\* 从资金池的合约逻辑来看，“池子里的币被买完”的情况不会出现。池子里的代币会随着买入减少，但价格会逐步升高。于是，池子里的代币无限趋近于0，代币价格不断上涨，趋近于无穷大。所以，池子代币数量不会完全变成0，只是会慢慢减少。而且随着代币价格越来越高，能买到的代币数量也会越来越少。如果想增加池子里的代币数量，可以通过增加流动性的方式实现。

* <mark style="color:blue;">重要提醒：</mark>不可直接向池子地址转账代币，否则会导致资金池内 USDT 被掏空。

### 21. **投入资金池的钱能不能取回来？**\* 创建流动性池时，你会获得一个 LP（流动性凭证）代币，代表你在池中的份额。 只要你没有销毁这个 LP 代币，就可以随时将资金池内的代币撤出。但具体能撤出多少，取决于当前池子内有多少币。

### 22. **别人买我的代币，钱去了哪里？是直接到我的地址吗？**\* 不是。别人购买你的代币，是把钱放到资金池里。然后资金池给他代币。如果是卖币，就是把币放到资金池里，资金池给他钱。所以，整个流程是依托于资金池运行的。如果你想获得用户买币的钱，将资金池撤了就可以。

* 用户买币：将钱转入资金池，资金池向用户发放代币；
* 用户卖币：将币转入资金池，资金池向用户发放钱；
* 项目方收款：需撤出资金池才能获得用户买币的资金。

### 23. **别人买我的代币后，我能冻结让他不能卖吗？**\* 如果你发行的代币拥有黑名单功能，就可以实现。但是这种功能具有较高的危险性，拥有该功能的代币可能会被检测为高风险代币。

### 24. **代币价格是怎么定的？**\* 代币初始价格，由第一次加池的比例决定。如果你加100 U和100个币，那么代币的上线价格就是1 U。如果你加100 U和10000个币，代币的上线价格就是0.01 U，以此类推。

* 加 100 USDT + 100 个币，初始价格 = 1 USDT / 个；
* 加 100 USDT + 10000 个币，初始价格 = 0.01 USDT / 个。
* 价格涨跌只与买卖有关。当买盘大于卖盘，价格上涨，反之下跌。简单来说，买的越多价格越涨，卖的越多价格越跌。

### 25. **那代币价格能固定吗？**\* 通过创建稳定池，可以让代币的价格在一个较小的范围内波动，从而实现价格的相对稳定。

* [Solana 链创建 CLMM 稳定池教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana 链 Meteora DLMM 创建流动性教程](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Sui 链创建 Cetus 稳定池教程](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. **听说 Solana 创建资金池需要市场ID？是这样吗？**\* 不完全是这样。Solana区块链上面平台提供六种资金池类型，分别是AMM、AMM V4、CPMM、CLMM、PumpSwap 和 DLMM 稳定池。这六个，仅 AMM 需要市场 ID（创建 AMM 前需先创建市场 ID，且需支付成本）如果你不想出这个费用，可以选择其他类型创建，可以参考下面的教程：

* [Solana 链 Raydium AMM 创建流动性（加池子）教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana 链 Raydium CPMM 创建流动性（加池子）教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana 链添加稳定币（CLMM）流动性教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana 链 PumpSwap 创建流动性并买入教程](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana 链 Meteora DLMM 创建流动性教程](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. **那到底什么是市场ID呢？**\* Openbook Market ID是一个独特的ID，允许您的代币在defi平台上进行交易。通过这个ID，各大交易平台可以识别到你的流动性，所以一个ID只能用来对应一个交易对（如USDT/SOL）。属于历史产品，非必需操作。

* [创建市场 ID 工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket)、[创建市场 ID 教程](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation)。

### 28. **为什么我已经创建了资金池，但是交易代币的时候还提示流动性不足？**\* 通常来说，流动性不足有两个原因：

* DEX 不支持该流动性（例：OKX 钱包聚合 DEX 不支持部分池子）；
* 交易数量大于资金池内代币数量，需增加流动性或降低交易金额。

### 29. 我创建的流动性是 BNB 交易对，可以用 USDT 购买吗？

* 没有问题，流动性资金池会自动将 USDT 换成 BNB 存在资金池里面的，所以无需担心，随意兑换。
