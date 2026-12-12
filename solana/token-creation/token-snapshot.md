---
description: 免费导出 Solana 代币的持币地址和持仓数据，可按持仓排名或最低持仓量筛选，无需连接钱包。
---

# Solana代币快照教程

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/Snapshot)** <!-- tool-cta -->

GTokenTool 的代币快照工具会读取某个代币在当前时间点的持仓分布，按你设置的条件筛选持币地址，并导出为 xlsx 文件。工具免费使用，不需要连接钱包。

快照常用于空投分发、确定投票权或奖励名单，也可以用来查看持币集中度、识别大户。

## 视频教程

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## 准备事项

1. 要快照的代币合约地址（Mint Address）。
2. 不需要连接钱包，也不收费。

## 操作步骤

### 1. 打开快照页面并选择主网

打开 [代币快照](https://sol.gtokentool.com/zh-CN/Token/Snapshot) 页面，在网络节点中选择 **Main**（主网）。此功能无需连接钱包。

<figure><img src="../../.gitbook/assets/image (529).png" alt=""><figcaption><p>打开代币快照页面并选择主网</p></figcaption></figure>

### 2. 输入代币地址

在“代币地址”中粘贴要快照的代币地址。识别成功后，下方会显示代币的名称和图标，请确认是你要查询的代币。

<figure><img src="../../.gitbook/assets/image (530).png" alt=""><figcaption><p>输入代币地址并显示代币信息</p></figcaption></figure>

### 3. 设置筛选条件，点击“立即快照”

在“快照数据筛选”中设置要导出的范围：

* **持仓排名**：选择 TOP100、TOP500、TOP1000、TOP2000 等档位，或在“数量”中填写要导出的地址条数。
* **最低代币持有量**：可选。填写后，只保留持有量不低于该值的地址。

设置好后，点击“立即快照”。

### 4. 查看并下载快照结果

快照完成后，可以在页面上查看结果，并下载快照数据（xlsx 文件，默认文件名为 wallets.xlsx），用于后续空投或分析。

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>下载快照信息</p></figcaption></figure>

## 结果与注意事项

* 页面提示下载成功、得到 xlsx 文件，即表示快照完成。
* 快照数据基于生成时的区块高度或时间点，之后持仓变动不会反映在已导出的文件中。如需最新数据，请重新快照。

## 常见问题

### Q: 快照工具支持哪些类型的代币？

**A:** 支持所有符合 SPL 标准的代币，包括标准代币、Token-2022 和持币分红代币。

### Q: 快照可以筛选哪些地址？

**A:** 可以筛选 Top 100–10000 的持币地址，或设定最低持仓数量，自定义筛选目标用户。

### Q: 快照结果能导出吗？

**A:** 可以，导出为 xlsx 文件，方便空投分发或市场分析。

### Q: 快照的数据准确吗？

**A:** 快照数据基于某一个区块高度或时间点，过了这个时间，持仓数据可能会发生变化。

### Q: 代币快照工具需要收费吗？

**A:** 不收费，免费使用。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
