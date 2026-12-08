---
description: Solana 账户租金是什么，为何可退，以及和 ATA、工具服务费的关系。
icon: coins
---

# Solana 租金

Solana 用账户存储数据。占用存储需要抵押 **租金（rent）**，以 SOL 计价；租金多少与账户数据大小有关。

## 要点

* 首次收到某个新 mint 时，常会自动创建 **ATA（关联代币账户）**，并锁住约 **0.00204 SOL** 量级租金（具体以网络与账户类型为准）。
* 多数情况下，**关闭账户后租金退回**给账户所有者。
* GTokenTool 的[租金回收](../wallet-management/rent-withdrawal.md)等工具，就是扫描并关闭不再需要的代币账户以取回租金（另计平台服务费）。

## 和平台服务费的区别

* **租金**：链上存储抵押，可退（关户后）。
* **平台服务费**：工具服务定价，按各页显示收取。
* **网络费**：每笔交易给网络的费用。

## 常见问题

### Q: 建池、建市场为什么一下子要很多 SOL？

**A:** 除平台费外，还要创建多个程序账户并支付租金（例如 OpenBook 队列、池账户）。这不是「矿工随意加价」，而是账户创建成本。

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
