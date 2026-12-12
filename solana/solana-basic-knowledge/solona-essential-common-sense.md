---
description: Solana 发币与加池新手需要先搞清的池类型、权限、内盘与一键发币差异。
---

# Solana小白必备常识

**[打开工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)** <!-- tool-cta -->

做 Solana 代币与流动性前，先分清池类型、权限含义，以及「内盘」和「一键发币」的差别，能少踩很多坑。

## 准备事项

1. 已安装钱包（见[Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 钱包中有少量 SOL 用于网络费与工具服务费。
3. 明确自己要做：标准发币 + 自建池，还是 Pump 等内盘玩法。

## 要点说明

### 常见池类型（Raydium 语境）

* **AMM / AMM V4（常被叫 V2 标准池）**：与 OpenBook 市场相关；GTokenTool CreatePool 选 AMM V4 时可自动建市场。传统路径对 Token-2022 支持弱。
* **CPMM**：较新的恒定乘积池，一般**不需要**自建 OpenBook，更适合 Token-2022。
* **CLMM**：集中流动性（类似 Uniswap V3 思路），可设价格区间，参数更复杂，也可做更「稳定」的做市区间。

在 GTokenTool 上这些入口都在 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)。

### 权限分别做什么

* **放弃更新权限**：不能再改名称、Logo 等元数据。
* **放弃冻结权限**：不能再冻结持有者代币账户；许多 DEX 创池会要求已放弃冻结。
* **放弃增发权限**：不能再铸新币，总量固定。

放弃后通常**不可恢复**，发币前先规划。

### 内盘 vs 一键发币

| 类型             | 资金池                                                                               | 代币归属            | 掌控权      |
| -------------- | --------------------------------------------------------------------------------- | --------------- | -------- |
| 内盘发币（如 Pump 类） | 常由协议曲线/内盘机制处理                                                                     | 项目方未必一开始持有全部流通盘 | 机制约束多    |
| 一键发币（SPL）      | 需自行 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) | 代币一般先到你的钱包      | 权限与加池更自主 |

### 加池一定要倒满总量吗？

不必。首次注入可以是总量的一部分，预留多少自行决定（不要超过钱包余额与总量约束）。

### 池子会被买到 0 吗？

恒定乘积下，池中代币会随买入变少、价格升高，理论上趋近 0 而不会「买光」。**不要**直接给池地址转代币充值，错误转账可能导致损失。

### 别人买币的钱进谁钱包？

买入资金进入**池子储备**，不是自动进项目方地址。项目方若要通过流动性变现，需按规则[移除流动性](../liquidity-management/remove-liquidity.md)（有 LP 且未燃烧/未锁死的前提下）。

## 常见问题

### Q: 想防撤池该怎么做？

**A:** 可[燃烧流动性](../liquidity-management/burn-liquidity.md)或[锁 LP](../lock/create-lock.md)，二者含义不同：燃烧永久放弃权益，锁仓是到期前不能动。

## 连接 GTokenTool

* **Telegram 社群**：[加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
