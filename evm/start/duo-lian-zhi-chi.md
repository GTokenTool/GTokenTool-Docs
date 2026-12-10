---
description: GTokenTool 支持的 EVM 网络、非 EVM 站点，以及哪些功能支持多链、哪些仅限特定链
---

# 多链支持

GTokenTool 的大部分功能跟随页面顶部的网络切换：在 BNB Chain 上怎么用，换到 Ethereum、Base、Arbitrum 等网络也是同一套操作。少数只在特定链开放的功能，在文末单独列出。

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

各链标准代币的部署费不同（BSC 0.05 BNB、ETH/Base/ARB 0.02 ETH、Core 1 CORE、X Layer 0.2 OKB、Conflux 200 CFX），其余网络和代币类型以创建页显示的为准；链上 Gas 另付。

## 非 EVM 平台（独立站点）

从左侧「多链」入口或网络菜单底部可以进入这四个站点：

| 平台 | 站点 | 能做什么 |
| --- | --- | --- |
| Solana | [sol.gtokentool.com](https://sol.gtokentool.com/) | SPL 代币发行、批量转账、市值机器人与建池工具 |
| TON | [ton.gtokentool.com](https://ton.gtokentool.com/) | Jetton 发行、代币信息修改、批量工具与权限放弃 |
| Sui | [sui.gtokentool.com](https://sui.gtokentool.com/) | 一键发币与代币工具 |
| Tron | [tron.gtokentool.com](https://tron.gtokentool.com/) | TRC-20 发币、批量转账与合约工具 |

## 哪些功能支持多链

下面这些功能都跟随顶部网络切换，换链后直接使用：

* 发币与代币管理（7 种代币类型）
* 建池与流动性：V2 添加/移除流动性、创建流动性并买入
* 批量工具：批量发送、多对多转账、批量 NFT、批量增加持币地址、批量 Swap
* 锁仓：代币锁、LP 锁、锁仓记录
* 钱包工具：批量生成钱包、靓号地址、余额查询、批量分发、资产迁移
* 链上工具：权限管理、合约靓号、批量调用、铭刻、代币快照、图片上传
* 官网生成、IDO、NFT、挖矿、打新

通用流程：选网络 → 连接钱包 → 填写参数 → 在钱包里签名。切错链时页面仍可浏览，但操作会被禁用或提示切换。

<figure><img src="../../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里切换网络</p></figcaption></figure>

## 仅限特定链的功能

| 功能 | 限制 | 页面上会看到 |
| --- | --- | --- |
| V3 稳定池 | 仅 BNB Chain 主网与测试网 | 「当前网络没有部署 V3 建池路由」 |
| 内盘与捆绑（FOUR / Flap 的创建、捆绑买入与一键卖出） | 仅 BNB Chain 主网 | 「仅在 BNB Chain 正式网提供服务」「当前网络不支持一键卖出」 |
| FOUR 一键卖出 | 仅 BNB Chain 主网 | 「当前网络不支持一键卖出」 |
| 市值机器人 / 跟单交易 / VIP 开通 | 会员需在 BNB Chain 正式网开通，开通后其他链可用 | 未开通时提示先切换到 BNB Chain |

## 常见问题

### Q: 为什么有的功能切到其他链就用不了？

**A:** 这些功能只在 BNB Chain 开放，见上面「仅限特定链的功能」。其余功能跟随网络切换，切错链时页面会给出提示。

### Q: 非 EVM 链能用到全部功能吗？

**A:** 不能。Solana、TON、Sui、Tron 是独立站点，只提供各自站点上的工具，完整功能以 EVM 网络为主。

### Q: 换网络后费用一样吗？

**A:** 不一样。平台部署费按网络和代币类型不同，链上 Gas 也各链不同，以页面显示和钱包确认页为准。
