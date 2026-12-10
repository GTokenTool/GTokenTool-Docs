---
description: GTokenTool 支持的 14 条 EVM 网络、各链费用，以及哪些功能可以跨链使用
---

# 多链一键发币

GTokenTool 的创建代币页同时支持 14 条 EVM 网络，各链用的是同一套表单和步骤，区别只有网络、代币标准和平台部署费。具体操作步骤见 [标准代币](../../chuang-jian-dai-bi/standard-token.md)，本文只列网络、费用和功能可用范围。

## 支持的网络与费用

在顶部网络菜单里切换网络；地址栏带 `?chainId=` 也可以直接打开对应网络。

| 网络 | chainId | 说明 |
| --- | --- | --- |
| BNB Chain（BSC） | 56 | BEP-20，发币和绝大多数工具的主网络 |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | Coinbase 的以太坊 L2 |
| Arbitrum One | 42161 | 以太坊 L2 |
| Polygon | 137 | EVM 网络 |
| opBNB | 204 | BNB Chain 的 L2 |
| Core | 1116 | EVM 兼容 |
| X Layer（OKB 链） | 196 | OKX 的 EVM 网络 |
| Conflux eSpace | 1030 | Conflux 的 EVM 兼容空间 |
| ApeChain | 33139 | EVM 网络 |
| Morph | 2818 | EVM 网络 |
| ARC | 5042 | EVM 网络 |
| Robinhood | 4663 | EVM 网络 |
| BNB Chain Testnet | 97 | 测试网，币没有实际价值 |

各链标准代币的部署费不同（BSC 0.05 BNB、ETH/Base/ARB 0.02 ETH、Core 1 CORE、X Layer 0.2 OKB、Conflux 200 CFX），其余网络和代币类型以创建页显示的为准；链上 Gas 另付。

## 其他功能的多链支持

创建代币之外，下面这些功能同样跟随顶部网络切换：建池与流动性（V2 添加/移除）、批量工具（发送、多对多、批量 NFT、批量增加持币地址、批量 Swap）、锁仓、钱包工具、链上工具、官网、IDO、NFT、挖矿、打新。

仅限 BNB Chain 的功能：

* **V3 稳定池**：仅 BNB Chain 主网与测试网。
* **内盘与捆绑**：FOUR / Flap 的创建、捆绑买入与一键卖出，仅 BNB Chain 主网。
* **市值机器人、跟单交易、VIP 开通**：会员在 BNB Chain 正式网开通，开通后其他链可用。

切错链时页面仍可浏览，但操作会被禁用或提示切换。

## 常见问题

### Q: 发币步骤在哪里看？

**A:** 见 [标准代币](../../chuang-jian-dai-bi/standard-token.md)，所有 EVM 网络共用同一套步骤和表单。

### Q: 哪些功能只能在 BNB Chain 用？

**A:** V3 稳定池、内盘与捆绑（FOUR / Flap）只在 BNB Chain 开放；市值机器人、跟单交易和 VIP 的会员需要在 BNB Chain 开通。其余功能跟随网络切换。

### Q: 换网络后费用一样吗？

**A:** 不一样。平台部署费按网络和代币类型不同，链上 Gas 也各链不同，以页面显示和钱包确认页为准。
