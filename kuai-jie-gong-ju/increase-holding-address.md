---
description: 项目生态持续发力，持币地址数量稳步增加，社区共识进一步增强。
---

# 批量增加持币地址

**GTokenTool**的 **批量增加持币地址工具**专为优化代币链上数据表现打造，旨在通过自动化分发提升项目链上持有人数。该工具支持**多钱包一键分发、小额随机转账、分发进度实时监控**等特点。其优势在于能快速美化持币数据，显著增强项目市场吸引力与公信力。特别适用于需进行数据运营、生态冷启动的 **Web3 项目方、市场推广团队及代币运营者**，是提升项目链上权重的高效管理神器。

## 准备事项

* 连接钱包并确认网络，钱包准备原生币付服务费和 Gas。
* 准备代币地址，以及每个新地址要发的数量。
* 确定要生成的地址数量。
* 服务费 0.01 原生币 / 200 个地址一批。

## 操作步骤


### 1. 连接钱包

<figure><img src="../.gitbook/assets/batch-batch-increase-holders-1.png" alt=""><figcaption><p>填写代币与数量</p></figcaption></figure>

进入页面：[https://gtokentool.com/increaseAddr](https://gtokentool.com/increaseAddr)，点击右上角，连接小狐狸钱包，并切换到主网（这里以BSC测试网为例)。

完成后，会看到 “链名称” 和 您的“钱包地址” ，如下图：

### 2. 输入配置信息

<figure><img src="../.gitbook/assets/batch-batch-increase-holders-2.png" alt=""><figcaption><p>设置地址数量</p></figcaption></figure>

假设我们增加20个持币地址，输入如下：

* 代币地址：0x0b29b9959e315e68c007b2cc376ea16f3c850951
* 单地址发放数量：120
* 总发放多少地址：30

输入完成后，下方会显示总分配代币数量和预估总费用。

{% hint style="warning" %}
若提示“增加持币地址失败”，请优先查看钱包中代币数量和BNB余额是否充足。
{% endhint %}

### 3. 完成

<figure><img src="../.gitbook/assets/batch-batch-increase-holders-3.png" alt=""><figcaption><p>核对服务费并执行</p></figcaption></figure>

点击 “`增加持币地址`” 按钮，会弹出两次钱包确认，第一次授权代币支出上限，第二次确认交易。在小狐狸上支付gas费点击“`确认`”，就完成了。

（注：因为每个用户网络速度不同，支付gas费用时可能会延迟1、2秒，属正常现象。）

## 结果与注意事项

* 工具会生成新地址并向每个地址发固定数量代币，用来增加持币地址数。
* 服务费按批收，每批最多 200 个地址。
* 代币需要先授权给批量合约。
* 先小额试跑，确认代币和数量无误再放大。

## 常见问题

### Q: 批量加持币地址有什么用？

**A:** 快速增加代币持币地址数量，提升项目热度与排名。

### Q: 对代币有影响吗？

**A:** 无负面影响，不影响流通与价格。

### Q: 需要消耗代币吗？

**A:** 需要，会向每个地址转入少量代币。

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
