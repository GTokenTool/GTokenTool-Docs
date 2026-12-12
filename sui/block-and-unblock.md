---
description: Sui 链拉黑与解除拉黑：在管理代币页冻结或解冻账户。
---

# Sui链拉黑&解除拉黑教程

**[打开工具](https://sui.gtokentool.com/zh-CN/Token/management)** <!-- tool-cta -->

GTokenTool 的 Sui 代币管理页内置冻结与解冻功能：打开「管理代币」，搜索或选择代币后，切换到「冻结账户 / 解冻账户」标签即可把地址加入或移出黑名单，也支持全局拉黑/解除全局拉黑，不需要再进入其他页面。

前提是代币在发行时开启了黑名单功能，且管理钱包持有对应的冻结权限。平台服务费为 **1 SUI / 笔**，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包内至少准备 **2 SUI**：服务费 1 SUI，另需覆盖网络 Gas。
3. 代币必须在发行时开启「黑名单」功能，且当前钱包持有冻结权限。

## 操作步骤

### 1. 打开管理代币并连接钱包

管理代币：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角确认网络为「主网」，点击「连接钱包」，建议使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 搜索或选择代币

在「搜索代币」输入代币地址点击「搜索」，或直接在「我的代币」里点击要操作的代币。

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="搜索或选择代币"><figcaption><p>搜索代币或从「我的代币」选择</p></figcaption></figure>

### 3. 冻结账户（拉黑地址）

点击「冻结账户」标签，在「地址」中输入要拉黑的地址：

* **拉黑**：把该地址加入黑名单
* **全局拉黑**：一次限制该代币的全部转账，适合紧急止损
* **解除全局拉黑**：恢复全局转账

<figure><img src="../.gitbook/assets/sui-manage-freeze-action.png" alt="管理代币操作"><figcaption><p>管理代币：对应标签页操作区</p></figcaption></figure>

核对地址后点击对应按钮，在钱包弹窗中确认交易（费用 1 SUI）。

### 4. 解冻账户（解除拉黑）

点击「解冻账户」标签，输入要解除拉黑的地址，点击「解除拉黑」，在钱包中确认。

<figure><img src="../.gitbook/assets/sui-manage-unfreeze-action.png" alt="管理代币操作"><figcaption><p>管理代币：对应标签页操作区</p></figcaption></figure>

### 5. 查看结果

操作成功后页面会显示交易哈希，点击哈希可以前往 Suiscan 查看交易结果。

## 结果与注意事项

* 操作成功会显示交易哈希，且能在 Suiscan 查到对应交易。
* 被拉黑的地址无法转入或转出该代币；解除后恢复正常。
* 只有发行时开启黑名单、且管理钱包持有冻结权限的代币才能执行。
* 服务费为 **1 SUI / 笔**（以页面显示为准），网络 Gas 另付；全局拉黑与普通拉黑分别计费。

## 常见问题

### Q: 拉黑入口在哪里？

**A:** 打开「管理代币」，选择代币后点击「冻结账户」或「解冻账户」标签即可，无需进入单独页面。

### Q: 为什么提示不能拉黑？

**A:** 代币必须在发行时开启「黑名单」功能，且当前钱包要持有冻结权限；两者缺一不可。

### Q: 拉黑后还能恢复吗？

**A:** 可以。切换到「解冻账户」，输入该地址提交一次即可。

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
