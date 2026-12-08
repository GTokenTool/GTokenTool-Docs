---
description: Jito Bundle（捆绑包）如何让多笔交易原子执行，以及在 GTokenTool 中的用途。
icon: boxes-stacked
---

# Jito 捆绑包

## 什么是 Jito Bundle？

Jito Bundle 把多笔交易打包，争取按顺序、**原子**执行：包内交易要么按设计一起成功上链，要么在失败场景下避免「只成功一半」的暴露（具体以保证人/区块构建结果为准）。

通俗例子：若「创建流动性 + 买入」打成一个捆绑包，可降低两笔分开上链时被夹击或中间插队的风险。

## 和 GTokenTool 的关系

1. **给验证者/构建者小费**：提高打包优先级。
2. **多步策略**：发币后的建池、买入、中转等工具里，若页面提供 Jito 选项，可按提示开启。
3. **不是万能**：参数错误、余额不足、账户权限不对时，捆绑同样会失败；失败时通常不收取平台成功服务费，但仍可能有网络成本。

## 常见问题

### Q: 所有 GTokenTool 操作都走 Jito 吗？

**A:** 否。仅部分工具/模式提供；看页面是否出现捆绑小费或 Jito 相关开关。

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
