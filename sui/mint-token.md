---
description: Sui 链铸造代币：给已发行代币增发并分发到指定地址。
icon: coins
---

# Sui链铸造代币教程

GTokenTool 的铸造代币工具用于给**已经发行过**的代币增发：先在下方选中代币，再填写接收地址与数量，确认后在钱包中签名。可以给多个地址一次增发，适合奖励分发与补充流动性。

平台服务费为 **1 SUI / 笔**，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Suiet 钱包或 Sui Wallet 插件：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Suiwallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 没有安装这两个钱包时，欧易 Web3 钱包也支持。
3. 钱包内至少准备 **2 SUI**：服务费 1 SUI，另需覆盖网络 Gas。
4. 需要持有该代币的增发权限（TreasuryCap）。

## 操作步骤

### 1. 连接钱包

铸造代币：[https://sui.gtokentool.com/zh-CN/Token/mint](https://sui.gtokentool.com/zh-CN/Token/mint)

进入铸造代币页面，右上角确认网络为「主网」，点击「连接钱包」，建议使用 Suiet 钱包。

<figure><img src="../.gitbook/assets/sui-mint.png" alt=""><figcaption><p>连接钱包（右上角确认主网）</p></figcaption></figure>

### 2. 选择代币

点击下拉选择框选择代币；若没有加载出代币，请点击「重新加载代币」。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-07-29.png" alt=""><figcaption><p>选择代币</p></figcaption></figure>

### 3. 输入铸币地址和数量

按示例格式填写接收地址与数量（**注意代币精度**），每行一个地址；可以给多个地址同时增发。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-09-36.png" alt=""><figcaption><p>输入铸币地址和数量</p></figcaption></figure>

### 4. 点击「铸造」并确认

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-11-05.png" alt=""><figcaption><p>钱包确认交易</p></figcaption></figure>

弹出钱包后点击确认，下方出现哈希值代表交易成功，可以点击去查看交易情况：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-18-44.png" alt=""><figcaption><p>交易成功哈希</p></figcaption></figure>

## 结果与注意事项

* 页面显示交易哈希，且能在 Suiscan 查到该笔交易，即表示增发成功。
* 只有持有增发权限（TreasuryCap）的钱包才能铸造；权限已放弃或转出时无法操作。
* 增发会按代币精度换算，数量填写前请核对精度，避免多发或少发。
* 服务费为 **1 SUI / 笔**，网络 Gas 另付。

## 常见问题

### Q: 可以给多个地址一次增发吗？

**A:** 可以。按行填写「地址,数量」，每行一个地址，一次签名完成。

### Q: 为什么铸造按钮不可用？

**A:** 常见原因是未选择代币、未连接钱包，或当前钱包没有该代币的增发权限。

### Q: 增发数量怎么换算？

**A:** 按代币精度换算，例如精度为 9 时，填 1 表示 1 枚代币。填写前请确认代币精度。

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
