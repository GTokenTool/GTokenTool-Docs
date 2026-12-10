---
description: GTokenTool 支持哪些 EVM 链发币、各链平台费与通用步骤
---

# 多链一键发币

GTokenTool 的创建代币页同时支持多条 EVM 链。各链用的是同一套表单，步骤完全一样，区别只有网络、代币标准和平台部署费。选好网络、填参数、在钱包里签名一次，代币就部署完成。

## 支持的链与费用

| 链 | 代币标准 | 平台部署费 |
| --- | --- | --- |
| [BNB Chain（BSC）](https://www.gtokentool.com/tokenfactory?chainId=56) | BEP-20 | 0.05 BNB |
| [Ethereum](https://www.gtokentool.com/tokenfactory?chainId=1) | ERC-20 | 0.02 ETH |
| [Base](https://www.gtokentool.com/tokenfactory?chainId=8453) | ERC-20 | 0.02 ETH |
| [Arbitrum One](https://www.gtokentool.com/tokenfactory?chainId=42161) | ERC-20 | 0.02 ETH |
| [Core](https://www.gtokentool.com/tokenfactory?chainId=1116) | ERC-20 兼容 | 1 CORE |
| [X Layer（OKB 链）](https://www.gtokentool.com/tokenfactory?chainId=196) | ERC-20 兼容 | 0.2 OKB |
| [Conflux eSpace](https://www.gtokentool.com/tokenfactory?chainId=1030) | ERC-20 兼容 | 200 CFX |

表中是标准代币的价格，活动价和调价以创建页显示的为准；链上 Gas 另付，金额以钱包确认页为准。

网络菜单里还能选 Polygon、opBNB、ApeChain、Morph、ARC、Robinhood 和 BNB Chain Testnet，用的也是同一套表单，费用以页面为准。Solana、TON、Sui、Tron 是独立站点，从网络菜单底部的「非 EVM 公链」进入。

## 通用步骤

1. 打开发币页：[https://www.gtokentool.com/tokenfactory](https://www.gtokentool.com/tokenfactory)，在顶部网络菜单里选链。
2. 点右上角「连接钱包」，选 Injected（浏览器扩展钱包，如 MetaMask）。
3. 选代币类型，填写名称、符号、精度和总量；所有者地址默认是当前钱包。
4. 核对平台部署费，点「创建代币」，在钱包里确认交易。

<figure><img src="../../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里选择链</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/bsc-form-2026-12.png" alt=""><figcaption><p>所有 EVM 链共用同一套表单</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/bsc-fee-2026-12.png" alt=""><figcaption><p>确认平台费后点「创建代币」</p></figcaption></figure>

## 通用要点

* 名称、符号、精度、总量和合约地址上链后都不能改，填写前确认好。
* 合约地址在部署前就能预览；想要更好记的地址，可以点「想要靓号地址？」换一个。
* 参数有问题会在钱包签名前拦截，部署失败不扣平台费。
* 平台费只在部署时收一次；代币的交易税（如果有）由合约执行，和平台费是两回事。
* 代币类型怎么选，见 [代币类型（7 种）](../../chuang-jian-dai-bi/dai-bi-lei-xing.md)。

## 常见问题

### Q: 发一个代币总共要多少钱？

**A:** 表格里的平台部署费，加上链上 Gas。Gas 随网络拥堵程度变化，以钱包确认页为准。

### Q: 列表里没有我想发的链怎么办？

**A:** 先看网络菜单：菜单里的 EVM 链都能用同一套表单发币。Solana、TON、Sui、Tron 用各自的站点，从菜单的「非 EVM 公链」进入。

### Q: 发完就能交易吗？

**A:** 不能。代币只是合约，买卖需要自己到建池工具里添加流动性。
