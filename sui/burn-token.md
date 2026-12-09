---
description: Sui 链燃烧代币：销毁钱包持有的代币，永久减少流通量。
icon: circle-minus
---

# Sui链燃烧代币教程

GTokenTool 的燃烧代币工具用于销毁自己钱包里持有的代币份额，永久减少总供应量。选中代币、填写销毁数量，确认后在钱包中签名即可完成，过程完全上链、公开透明。

平台服务费为 **1 SUI / 笔**，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Suiet 钱包或 Sui Wallet 插件：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Suiwallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 没有安装这两个钱包时，欧易 Web3 钱包也支持。
3. 钱包内至少准备 **2 SUI**：服务费 1 SUI，另需覆盖网络 Gas。
4. 待销毁的代币需在当前连接的钱包中。

## 操作步骤

### 1. 连接钱包

燃烧代币：[https://sui.gtokentool.com/zh-CN/Token/burn](https://sui.gtokentool.com/zh-CN/Token/burn)

进入燃烧代币页面，右上角确认网络为「主网」，点击「连接钱包」，建议使用 Suiet 钱包。

<figure><img src="../.gitbook/assets/sui-burn.png" alt=""><figcaption><p>连接钱包（右上角确认主网）</p></figcaption></figure>

### 2. 选择代币

点击下拉选择框选择代币；若没找到代币，点击「重新加载代币」。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-07_14-09-11.png" alt=""><figcaption><p>选择代币</p></figcaption></figure>

### 3. 输入要燃烧的数量

<figure><img src="../.gitbook/assets/Snipaste_2025-11-07_14-10-06.png" alt=""><figcaption><p>输入燃烧数量</p></figcaption></figure>

### 4. 点击「燃烧」并确认

弹出钱包后，点击确认。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-07_14-11-07.png" alt=""><figcaption><p>钱包确认交易</p></figcaption></figure>

交易成功后，页面会显示交易哈希，可以点击去查看交易情况：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-07_14-11-29.png" alt=""><figcaption><p>燃烧成功哈希</p></figcaption></figure>

## 结果与注意事项

* 页面显示交易哈希，且能在 Suiscan 查到该笔交易，即表示销毁成功。
* 燃烧会**永久减少总供应量，不能撤销**，请确认代币与数量后再签名。
* 需要持有对应代币的权限（TreasuryCap）才能销毁；只能销毁当前钱包持有的份额。
* 服务费为 **1 SUI / 笔**，网络 Gas 另付。

## 常见问题

### Q: 销毁代币可以撤销吗？

**A:** 不可以。销毁会永久减少供应量，交易确认后无法恢复，请仔细核对数量。

### Q: 销毁的是哪个钱包里的代币？

**A:** 当前连接钱包持有的代币。销毁前页面会显示可销毁余额，超出部分无法提交。

### Q: 为什么提示没有权限？

**A:** 燃烧需要持有该代币的 TreasuryCap（增发/燃烧权限）。如果权限已转给其他地址或已放弃，就无法继续操作。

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
