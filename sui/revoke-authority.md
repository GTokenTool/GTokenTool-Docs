---
description: Sui 链放弃权限：放弃代币的增发或冻结权限。
icon: lock
---

# Sui链放弃权限教程

GTokenTool 的「管理代币」页面支持放弃代币权限：可以放弃增发权限或冻结权限，让代币合约不再具备对应能力。放弃权限是不可逆操作，提交前请确认代币与权限类型。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Suiet 钱包或 Sui Wallet 插件：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Suiwallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 没有安装这两个钱包时，欧易 Web3 钱包也支持。
3. 钱包内至少准备 **3 SUI**，用于服务费与网络 Gas。
4. 当前钱包需持有要放弃的权限（增发 / 冻结）。

## 操作步骤

### 1. 连接钱包

管理代币：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

进入管理代币页面，右上角确认网络为「主网」，点击「连接钱包」，建议使用 Suiet 钱包。

<figure><img src="../.gitbook/assets/sui-management.png" alt=""><figcaption><p>连接钱包（右上角确认主网）</p></figcaption></figure>

### 2. 搜索或选择代币

在「管理代币」页面输入代币地址点击「搜索」，或连接钱包后从列表选择代币。选中后，页面底部会显示「更改信息 / 铸造代币 / 燃烧代币 / 冻结账户 / 解冻账户 / 放弃权限」标签。

<figure><img src="../.gitbook/assets/Snipaste_2025-12-22_10-49-30.png" alt=""><figcaption><p>选择代币进行权限控制</p></figcaption></figure>

### 3. 放弃权限

切换到「放弃权限」标签，勾选要放弃的权限（冻结权限 / 增发权限），点击「确定」。

<figure><img src="../.gitbook/assets/Snipaste_2025-12-22_10-44-47.png" alt=""><figcaption><p>选择放弃冻结权限</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-12-22_10-44-22.png" alt=""><figcaption><p>选择放弃增发权限</p></figcaption></figure>

弹出钱包后，点击确认。交易成功会弹出提示。

## 结果与注意事项

* 放弃权限是**不可逆操作**：放弃增发权限后无法再增发，放弃冻结权限后无法再冻结/解冻地址。
* 只有持有对应权限的钱包才能执行；权限已转出时无法操作。
* 提交前请确认代币与权限类型，避免误放弃影响后续运营。
* 需支付服务费与网络 Gas，具体以页面提示为准。

## 常见问题

### Q: 放弃权限后能恢复吗？

**A:** 不能。链上权限放弃后不可恢复，操作前请确认代币与权限类型。

### Q: 放弃增发权限和冻结权限有什么区别？

**A:** 放弃增发后不能再铸造新代币；放弃冻结后不能再冻结或解冻地址。两者可以分别放弃。

### Q: 为什么按钮不可用？

**A:** 常见原因是未选择代币、未连接钱包，或当前钱包没有对应权限。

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
