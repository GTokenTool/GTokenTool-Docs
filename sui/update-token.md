---
description: Sui 链更新代币信息：修改名称、符号、Logo 与简介。
icon: arrows-rotate
---

# Sui链更新代币信息教程

GTokenTool 的「管理代币」页面支持更新已发行代币的元数据：修改名称、符号、Logo 与简介等。名称、符号与精度在发行时写入链上，部分字段能否修改取决于代币是否保留元数据修改权限。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Suiet 钱包或 Sui Wallet 插件：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Suiwallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 没有安装这两个钱包时，欧易 Web3 钱包也支持。
3. 钱包内至少准备 **6 SUI**，用于服务费与网络 Gas。
4. 当前钱包需持有该代币的元数据修改权限。

## 操作步骤

### 1. 连接钱包

管理代币：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

进入管理代币页面，右上角确认网络为「主网」，点击「连接钱包」，建议使用 Suiet 钱包。

<figure><img src="../.gitbook/assets/sui-management.png" alt=""><figcaption><p>连接钱包（右上角确认主网）</p></figcaption></figure>

### 2. 搜索或选择代币

在「管理代币」页面输入代币地址点击「搜索」，或连接钱包后从列表选择代币。选中后默认进入「更改信息」标签。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-27-13.png" alt=""><figcaption><p>选择代币更改信息</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-27-39.png" alt=""><figcaption><p>更改信息页面</p></figcaption></figure>

### 3. 确认代币信息

若列表没有加载出来，请刷新页面后重试；选中代币后会显示当前的名称、符号、Logo 与简介。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-29-23.png" alt=""><figcaption><p>选择代币</p></figcaption></figure>

### 4. 更改信息

在「更改信息」中修改需要更新的内容，例如名称、符号、Logo 或简介。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-30-58.png" alt=""><figcaption><p>更改代币信息</p></figcaption></figure>

### 5. 点击「确认」并签名

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-33-34.png" alt=""><figcaption><p>钱包确认交易</p></figcaption></figure>

弹出钱包后点击确认。交易成功会有提示，下方会显示哈希值，可以点击查看交易情况：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_13-33-52.png" alt=""><figcaption><p>交易成功哈希</p></figcaption></figure>

## 结果与注意事项

* 页面显示交易哈希，且能在 Suiscan 查到该笔交易，即表示更新成功。
* 能否修改取决于代币的元数据权限；权限已放弃或转出时无法更新。
* 名称、符号等元数据会同步到钱包与区块浏览器的展示，修改后可能需要刷新缓存。
* 需支付服务费与网络 Gas，具体以页面提示为准。

## 常见问题

### Q: 可以修改哪些信息？

**A:** 通常包括名称、符号、Logo 与简介，具体以「更改信息」页面可编辑的字段为准。

### Q: 为什么提示没有权限？

**A:** 更新元数据需要持有对应的修改权限；若发行时未保留或已放弃权限，就无法修改。

### Q: 修改后钱包里没变化？

**A:** 钱包与浏览器可能缓存了旧图标或名称，等待一段时间或重新导入代币后即可更新。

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
