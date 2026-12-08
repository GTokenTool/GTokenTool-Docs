---
description: Solana / GTokenTool 使用中常见 Program Error 提示及对应处理思路。
icon: triangle-exclamation
---

# Solana链上常见报错信息整理

链上报错通常来自某条指令失败。钱包或页面里的 `Instruction #N Failed` 表示第 N 条指令出错；下面整理几类高频含义。

## 准备事项

1. 复制完整报错原文（含 Instruction 编号）。
2. 在 [Solscan](https://solscan.io) 打开交易签名查看日志。
3. 确认网络是 Mainnet、钱包余额足够。

## 常见报错

### Account is frozen

**含义：** 代币账户被冻结。未放弃冻结权限时，拥有冻结权限的一方可冻结 ATA，导致无法转账或交易。

**处理：** 若你是发行方，检查是否误冻结；交易对方账户被冻则无法成交。发币后若需上 DEX，通常应放弃冻结权限。

### Instruction #N Failed - InvalidInput / null

**含义：** 第 N 条指令参数不合法或输入为空。

**处理：** 检查代币地址、数量、池类型、滑点、开盘时间等是否填错；刷新页面后重试；不要用测试网地址在主网提交。

### insufficient funds

**含义：** 余额不足（SOL 或某 SPL）。

**处理：** 补充 SOL（服务费 + 租金 + 优先费）或补充对应代币数量后再提交。

### 其他排查顺序

1. 换官方 RPC / 稍后再试（拥堵时易超时）。
2. 清除站点缓存（见[清缓存教程](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)）。
3. 确认选对池类型（撤错 DEX 会提示无仓位）。
4. 到 Telegram 群提问时附上**交易签名**与截图。

## 常见问题

### Q: 报错里的 #3、#5 有固定含义吗？

**A:** 编号只表示指令顺序，具体原因要看该指令的程序日志，不能单凭数字判断。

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
