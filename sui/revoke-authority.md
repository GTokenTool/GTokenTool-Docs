---
description: Sui 链放弃权限：在管理代币页放弃增发或冻结权限。
---

# Sui链放弃权限教程

**[打开工具](https://sui.gtokentool.com/zh-CN/Token/management)** <!-- tool-cta -->

GTokenTool 的 Sui 代币管理页内置「放弃权限」功能：打开「管理代币」，搜索或选择代币后，切换到「放弃权限」标签，勾选要放弃的权限并提交即可，不需要再进入其他页面。放弃权限是不可逆操作，提交前请确认代币与权限类型。

该操作**不收取服务费（费用 0 SUI）**，只需支付网络 Gas。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包内准备少量 SUI 支付网络 Gas。
3. 当前钱包需持有要放弃的权限（增发 / 冻结）。

## 操作步骤

### 1. 打开管理代币并连接钱包

管理代币：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角确认网络为「主网」，点击「连接钱包」，建议使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 搜索或选择代币

在「搜索代币」输入代币地址点击「搜索」，或直接在「我的代币」里点击要操作的代币。

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="搜索或选择代币"><figcaption><p>搜索代币或从「我的代币」选择</p></figcaption></figure>

### 3. 切换到「放弃权限」并勾选权限

点击页面上方的「放弃权限」标签，页面会显示当前代币地址与两个开关：

* **放弃冻结权限**
* **放弃增发权限**

按需要勾选，核对后点击「放弃选中权限」。页面会提示「此操作不可逆，请只放弃确定不再需要的权限」。

<figure><img src="../.gitbook/assets/sui-manage-revoke-action.png" alt="管理代币操作"><figcaption><p>管理代币：对应标签页操作区</p></figcaption></figure>

### 4. 在钱包确认

在钱包弹窗中确认交易。费用为 0 SUI，仅需网络 Gas。

## 结果与注意事项

* 放弃权限是**不可逆操作**：放弃增发权限后无法再增发，放弃冻结权限后无法再冻结/解冻地址。
* 只有持有对应权限的钱包才能执行；权限已转出时无法操作。
* 提交前请确认代币与权限类型，避免误放弃影响后续运营。
* 该操作服务费为 0 SUI，仅需网络 Gas。

## 常见问题

### Q: 放弃权限入口在哪里？

**A:** 打开「管理代币」，选择代币后点击「放弃权限」标签即可，无需进入单独页面。

### Q: 放弃权限后能恢复吗？

**A:** 不能。链上权限放弃后不可恢复，操作前请确认代币与权限类型。

### Q: 放弃增发权限和冻结权限有什么区别？

**A:** 放弃增发后不能再铸造新代币；放弃冻结后不能再冻结或解冻地址。两者可以分别放弃。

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
