---
description: 完全免费，高效便捷的一站式工具，支持同时查询多个钱包地址余额并导出，提升操作效率，适合个人及团队管理大规模资产。
---

# 批量检查钱包余额

**GTokenTool**的 **批量查询钱包余额工具**是一款高效的链上资产管理利器，旨在实现多地址资产状况的一键快速核验。该工具支持**海量地址同步查询、原生及代币余额全覆盖、数据实时更新导出**等特点。其优势在于无需手动逐个查看，极大地提升了资产盘点效率与准确性。特别适用于拥有多账户体系的 **Web3 投资者、空投猎人及机构管理团队**，是实现资产全局监控、优化资金调度的必备工具。

## 准备事项

* 准备要查询的钱包地址列表，一行一个。
* 确认网络；工具只读，不会发起交易。

## 操作步骤

### 1. 粘贴地址并选择查询对象

打开 [批量检查余额](https://gtokentool.com/batchCheckBalance?chainId=56)，把地址粘贴到列表里，支持换行、逗号、分号或空格分隔，重复地址会自动去重。代币地址留空就是查原生币。

<figure><img src="../.gitbook/assets/batch2-cb-list.png" alt=""><figcaption><p>粘贴地址，确认有效数量；代币地址可留空</p></figcaption></figure>

### 2. 点「查询余额」

一批地址走一次批量请求，结果会列出每个地址的原生币或代币余额。

<figure><img src="../.gitbook/assets/batch2-cb-result.png" alt=""><figcaption><p>查询结果：地址、余额与总计</p></figcaption></figure>

### 3. 导出或继续操作

结果可以导出成表格，也可以直接带去批量转账继续分发。

## 结果与注意事项

* 批量读取地址的原生币和代币余额，只读不花钱。
* 结果可以导出，方便核对空投名单。
* 地址格式不对会跳过或标红。

## 常见问题

### Q: 批量查余额支持哪些资产？

**A:** 支持查询多条公链的代币余额。

### Q: 为什么有的地址显示余额为 0？

**A:** 该地址确实无余额，或代币合约未正确填写。

### Q: 需要消耗 Gas 或手续费吗？

**A:** 余额查询是链上只读操作，不消耗 Gas，不收费。

### 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/GTokenTool/GTokenTool-Docs)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
