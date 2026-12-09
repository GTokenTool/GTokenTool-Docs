---
description: GTokenTool 把「发币 → 加池 → 锁仓 → 批量分发 → 市值运营」这条链上运营全流程，做成了现成工具：按链切换、即开即用。
icon: list
---

# 功能总览

### BNB Chain（www.gtokentool.com）

| 分类      | 功能             | 一句话                                                     | 入口                                                                        |
| ------- | -------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| 发币      | 一键发币           | 标准 / 黑洞分红 / 营销回流 / 持币分红 / 加池 LP / 持币生息 / NFT 分红，共 7 种类型 | [tokenfactory](https://www.gtokentool.com/tokenfactory)                   |
| 打新      | 创建打新（符文 / 铭文）  | 固定单价、销毁空投与限购设置                                          | [createInscription](https://www.gtokentool.com/createInscription)         |
| 打新      | 打新             | 链上固定单价抢新币，实时看单价、进度与每份数量                                 | [fwlist](https://www.gtokentool.com/fwlist)                               |
| 流动性     | 添加 / 撤除 V2 流动性 | 常规加池、撤池                                                 | [addliquidity](https://www.gtokentool.com/addliquidity)                   |
| 流动性     | 创建 V3 稳定池      | 单币建 PancakeSwap V3 窄区间池                                 | [stableSwap](https://www.gtokentool.com/stableSwap)                       |
| 流动性     | 建池同时抢买         | 建池与首笔买入同区块完成                                            | [createLiquidityAndBuy](https://www.gtokentool.com/createLiquidityAndBuy) |
| 内盘 / 交易 | 蝴蝶内盘（Flap）     | 内盘创建与批量买入                                               | [flap](https://www.gtokentool.com/flap)                                   |
| 内盘 / 交易 | Four 专区        | Four.meme 创建并捆绑买入                                       | [bundle](https://www.gtokentool.com/bundle)                               |
| 内盘 / 交易 | 一键卖出           | 多地址同区块捆绑卖出，支持 FOUR / V2 / V3                            | [FourSell](https://www.gtokentool.com/FourSell)                           |
| 批量      | 批量转账 / 空投      | 一次给最多 200 个地址发币                                         | [sendertoken](https://www.gtokentool.com/sendertoken)                     |
| 批量      | 批量归集           | 把多个钱包的资产集中到一个地址                                         | [collection](https://www.gtokentool.com/collection)                       |
| 批量      | 批量发送 NFT       | 一次转出多个 NFT                                              | [sendernft](https://www.gtokentool.com/sendernft)                         |
| 锁仓      | 代币锁仓           | 定期 / 线性锁自己的币                                            | [tokenlock](https://www.gtokentool.com/tokenlock)                         |
| 锁仓      | LP 流动性锁定       | 锁池，证明不跑路                                                | [lplock](https://www.gtokentool.com/lplock)                               |
| 锁仓      | 我的锁定记录         | 查看自己的锁定记录                                               | [lockrecords](https://www.gtokentool.com/lockrecords)                     |
| 质押挖矿    | 创建质押挖矿         | 每日奖励、锁仓期与推荐返利                                           | [mining](https://www.gtokentool.com/mining)                               |
| 质押挖矿    | 质押挖矿列表         | 查看质押代币、奖励与参与人数                                          | [miningList](https://www.gtokentool.com/miningList)                       |
| 质押挖矿    | 创建质押 NFT       | 把 NFT 挖矿与奖励代币结合                                         | [pledgeNFT](https://www.gtokentool.com/pledgeNFT)                         |
| 质押挖矿    | 质押 NFT 列表      | NFT 矿池的奖励与参与人数                                          | [miningListnft](https://www.gtokentool.com/miningListnft)                 |
| 运营      | 市值管理（市值机器人）    | 自动做成交 / 市值，会员与推荐奖励可查                                    | [bot](https://www.gtokentool.com/bot)                                     |
| 运营      | IDO 预售         | 设置时间、额度、汇率与推荐奖励                                         | [idov2](https://www.gtokentool.com/idov2)                                 |
| 运营      | 增加持币地址         | 通过机制让持币地址增长                                             | [increaseAddr](https://www.gtokentool.com/increaseAddr)                   |
| 钱包      | 钱包工具           | 批量生成、靓号钱包、批量查余额、隐匿转账                                    | [wallet](https://www.gtokentool.com/wallet)                               |
| 资产      | 代币管理           | 管理已发行的代币                                                | [managetokens](https://www.gtokentool.com/managetokens)                   |
| 工具      | 创建 NFT         | 一键发 NFT                                                 | [nft](https://www.gtokentool.com/nft)                                     |
| 工具      | 合约靓号           | 生成好记的合约地址                                               | [tool/vanity](https://www.gtokentool.com/tool/vanity)                     |

### Solana（sol.gtokentool.com）

| 分类  | 功能                              | 一句话                            | 入口                                                                                                                          |
| --- | ------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| 发币  | 一键发币                            | 标准 / Token-2022 税币 / 持币分红      | [Token/createToken](https://sol.gtokentool.com/Token/createToken)                                                           |
| 发币  | 克隆代币                            | 复刻一个已有代币                       | [Token/cloneToken](https://sol.gtokentool.com/Token/cloneToken)                                                             |
| 发币  | 权限管理                            | 增发、更新元数据、权限变更、冻结、销毁、提取费用       | [Token/management](https://sol.gtokentool.com/Token/management)                                                             |
| 发币  | 代币快照 / 审计                       | 持币快照、合约审计                      | [Token/Snapshot](https://sol.gtokentool.com/Token/Snapshot) · [Token/audit](https://sol.gtokentool.com/Token/audit)         |
| NFT | NFT 铸造                          | 一键铸造 NFT                       | [nft-mint](https://sol.gtokentool.com/nft-mint)                                                                             |
| 流动性 | 建池 / 撤池                         | 创建池子、单笔或批量撤池                   | [liquidityManagement](https://sol.gtokentool.com/liquidityManagement/CreatePool)                                            |
| 锁仓  | 创建锁仓                            | 代币锁仓                           | [locks/createLock](https://sol.gtokentool.com/locks/createLock)                                                             |
| 批量  | 批量转账 / 归集                       | 批量发送、批量归集                      | [batchTransfer](https://sol.gtokentool.com/batchTool/batchTransfer) · [gather](https://sol.gtokentool.com/batchTool/gather) |
| 钱包  | 批量建钱包 / 靓号 / 资产迁移 / 中继转账 / WSOL | 多号管理与资产迁移                      | [walletManagement](https://sol.gtokentool.com/walletManagement)                                                             |
| IDO | 预售                              | 发行与认购                          | [ido](https://sol.gtokentool.com/ido)                                                                                       |
| 运营  | 市值 / 定向买入 / 跟卖 / 自动冻结           | Raydium / Pump / Jup 等处做市与交易工具 | [market](https://sol.gtokentool.com/market)                                                                                 |
| 运营  | Pump 工具集                        | 捆绑买入 / 卖出 / 迁移买入 / 微交易 / 做市买单  | [pump](https://sol.gtokentool.com/pump)                                                                                     |

### 其他公链（简要）

* **以太坊 / Arbitrum / Base / Core / OKB（X Layer）/ Polygon / CFX**：用主站同一套发币与批量工具，顶部切换网络即可。发币直达：[以太坊](https://www.gtokentool.com/tokenfactory?chainId=1) · [Arbitrum](https://www.gtokentool.com/tokenfactory?chainId=42161) · [Base](https://www.gtokentool.com/tokenfactory?chainId=8453) · [Core](https://www.gtokentool.com/tokenfactory?chainId=1116) · [OKB（X Layer）](https://www.gtokentool.com/tokenfactory?chainId=196) · [Polygon](https://www.gtokentool.com/tokenfactory?chainId=137) · [CFX](https://www.gtokentool.com/tokenfactory?chainId=1030)&#x20;
* **TRON**（[tron.gtokentool.com](https://tron.gtokentool.com)）：[发币（含源码开源）](https://tron.gtokentool.com/createToken) · [批量发送](https://tron.gtokentool.com/batchSender) · [批量归集](https://tron.gtokentool.com/collect) · [能量租赁](https://tron.gtokentool.com/energy)
* **TON**（[ton.gtokentool.com](https://ton.gtokentool.com)）：[发币](https://ton.gtokentool.com/create) · [多签发送](https://ton.gtokentool.com/send?tab=0) · [批量建钱包](https://ton.gtokentool.com/send?tab=2) · [批量归集](https://ton.gtokentool.com/collection) · [流动性](https://ton.gtokentool.com/fluidity/create)
* **SUI**（[sui.gtokentool.com](https://sui.gtokentool.com)）：[发币](https://sui.gtokentool.com/Token/createToken) · [增发](https://sui.gtokentool.com/Token/mint) · [权限管理 / 弃权](https://sui.gtokentool.com/Token/management) · [燃烧](https://sui.gtokentool.com/Token/burn) · [拉黑 / 冻结](https://sui.gtokentool.com/Token/block) · [批量转账](https://sui.gtokentool.com/batchTool/batchTransfer) · [建池与 LP](https://sui.gtokentool.com/LiquidityManagement/createPool) · [市值机器人](https://sui.gtokentool.com/market)

### 链支持限制

* 主站的**玩法类工具（Flap 内盘、Four 专区、同区块买 / 卖、市值管理、IDO、打新、挖矿等）仅在 BNB Chain 主网**提供；不支持的链可浏览，但操作按钮会禁用并提示切换。
* Solana 有**独立的**市值 / Pump 工具集，与 BNB 那套各自独立。
* 任意工具可用 `?chainId=` 直达指定 EVM 链，例如 `?chainId=56`（BNB）、`?chainId=8453`（Base）。

### 费用

见 [服务费用](https://docs.gtokentool.com/fu-wu-fei-yong) 页，实际以平台实时显示为准。

### 从哪开始

* BNB 发币 → [tokenfactory](https://www.gtokentool.com/tokenfactory)
* Solana 发币 → [Token/createToken](https://sol.gtokentool.com/Token/createToken)
* 已发币要开盘 → [添加流动性](https://www.gtokentool.com/addliquidity)（BNB）· [建池](https://sol.gtokentool.com/liquidityManagement/CreatePool)（Solana）
