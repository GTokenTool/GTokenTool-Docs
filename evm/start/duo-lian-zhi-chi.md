---
description: GTokenTool 支持的 14 条 EVM 网络，以及哪些功能可以跨链使用
---

# 多链支持

GTokenTool 的创建页和大部分工具都跟随页面顶部的网络切换：在 BNB Chain 上怎么用，换到 Ethereum、Base、Arbitrum 等网络也是同一套操作。少数只在特定链开放的功能，下面单独列出。

具体怎么发币、每一步怎么操作，见 [标准代币](../../chuang-jian-dai-bi/standard-token.md)。

## EVM 网络（14 条）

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

公共 Gas 用各链原生币；平台部署费按网络和代币类型不同（标准代币：BSC 0.05 BNB、ETH/Base/ARB 0.02 ETH、Core 1 CORE、X Layer 0.2 OKB、Conflux 200 CFX），其余以创建页显示的为准。

## 哪些功能支持多链

跟随顶部网络切换、换链后直接可用：

* 发币与代币管理（7 种代币类型）
* 建池与流动性：V2 添加/移除流动性、创建流动性并买入
* 批量工具：批量发送、多对多、批量 NFT、增加持币地址、批量检查余额、批量归集
* 锁仓：代币锁、LP 锁、锁定记录
* 钱包工具：批量生成、靓号钱包、余额查询、隐匿转账、资产迁移
* 链上工具：权限管理、合约靓号、批量调用、铭刻、代币快照、图片上传
* 官网、IDO、NFT、挖矿、打新

## 仅限 BNB Chain 的功能

* **V3 稳定池**：仅 BNB Chain 主网与测试网。
* **内盘与捆绑**：FOUR / Flap 的创建、捆绑买入与一键卖出，仅 BNB Chain 主网。
* **市值机器人、跟单交易**：机器人跟网络菜单走、各链可用；**市值会员**只能在 BNB Chain 开通，开通后各链通用。

切错链时页面仍可浏览，但操作会被禁用或提示切换。

## 常见问题

### Q: 为什么有的功能切到其他链就不能用？

**A:** V3 稳定池和内盘与捆绑只在 BNB Chain 开放；市值会员需要在 BNB Chain 开通。其余功能跟随网络切换。

### Q: 换网络后费用一样吗？

**A:** 不一样。平台部署费按网络和代币类型不同，链上 Gas 也各链不同，以页面显示和钱包确认页为准。
