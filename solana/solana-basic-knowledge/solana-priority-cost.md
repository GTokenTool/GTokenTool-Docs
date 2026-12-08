---
description: Solana 优先级费用如何影响上链速度，以及 GTokenTool 中的档位概念。
icon: gauge
---

# Solana 优先级费用

优先级费用是你付给验证者、用于**提高交易打包优先级**的额外 SOL。网络拥堵时，提高优先费往往能降低长时间 pending 的概率。

## 要点

* 类似其他链里「给矿工/验证者的小费」，但模型与 Ethereum Gas 拍卖不同。
* GTokenTool 部分工具会提供优先费档位或 Jito 小费选项；具体上限与默认值以**当前页面**为准。
* 旧文档曾给出示意：较低档单笔优先费可低至约 **0.00015 SOL** 量级，较高档可能到约 **0.003 SOL** 量级——仅作数量级参考，请以提交前报价为准。

## 操作建议

1. 平常网络用默认档即可。
2. 抢开盘、捆绑买入等场景再提高小费/优先费。
3. 优先费打得再高，指令本身失败仍会失败；先保证参数正确。

## 常见问题

### Q: 优先费和服务费是一回事吗？

**A:** 不是。服务费是平台收费；优先费/Jito 小费是给网络或区块构建相关方的加速费用。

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
