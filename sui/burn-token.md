---
description: Sui 链燃烧代币：在管理代币页销毁持有的代币。
---

# Sui链燃烧代币教程

**[打开工具](https://sui.gtokentool.com/zh-CN/Token/management)** <!-- tool-cta -->

GTokenTool 的 Sui 代币管理页内置燃烧功能：打开「管理代币」，搜索或选择代币后，切换到「燃烧代币」标签即可销毁钱包里的代币份额，不需要再进入其他页面。销毁会永久减少总供应量，过程完全上链。

平台服务费为 **1 SUI / 笔**，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包内至少准备 **2 SUI**：服务费 1 SUI，另需覆盖网络 Gas。
3. 待销毁的代币需在当前连接的钱包中。

## 操作步骤

### 1. 打开管理代币并连接钱包

管理代币：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角确认网络为「主网」，点击「连接钱包」，建议使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 搜索或选择代币

在「搜索代币」输入代币地址点击「搜索」，或直接在「我的代币」里点击要销毁的代币。

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="搜索或选择代币"><figcaption><p>搜索代币或从「我的代币」选择</p></figcaption></figure>

### 3. 切换到「燃烧代币」并填写数量

点击页面上方的「燃烧代币」标签，在「金额」中输入要销毁的代币数量。

<figure><img src="../.gitbook/assets/sui-manage-burn-action.png" alt="管理代币操作"><figcaption><p>管理代币：对应标签页操作区</p></figcaption></figure>

### 4. 点击「燃烧」并在钱包确认

核对数量后点击「燃烧」，在钱包弹窗中确认交易。页面显示费用 1 SUI。

### 5. 查看结果

交易成功后页面会显示交易哈希，点击哈希可以前往 Suiscan 查看销毁结果。

## 结果与注意事项

* 页面显示交易哈希，且能在 Suiscan 查到，即表示销毁成功。
* 燃烧会**永久减少总供应量，不能撤销**，请确认代币与数量后再签名。
* 需要持有对应代币的权限（TreasuryCap）才能销毁；只能销毁当前钱包持有的份额。
* 服务费为 **1 SUI / 笔**，网络 Gas 另付。

## 常见问题

### Q: 燃烧入口在哪里？

**A:** 打开「管理代币」，搜索或选择代币后，点击页面上方的「燃烧代币」标签即可。

### Q: 销毁代币可以撤销吗？

**A:** 不可以。销毁会永久减少供应量，交易确认后无法恢复，请仔细核对数量。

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
