---
description: 放弃Solana代币的增发、冻结和更改权限
icon: lock-keyhole
---

# Solana权限管理（增发、冻结、弃权）

## 📌核心摘要

* **核心功能**：\
  本教程详解 Solana 代币的三大核心权限控制：**增发**、**冻结**与**元数据修改**。重点指导项目方如何**放弃这些权限**，以实现代币合约的不可变性。
* **关键概念**：
  * **放弃增发权**：锁定总供应量，防止通货膨胀，是建立社区信任的第一步。
  * **放弃冻结权**：确保用户资产安全，防止项目方随意冻结账户。
  * **放弃修改权**：锁定代币信息（如名称、图标），证明项目方无法“ rug pull ”（撤资跑路）。
* **核心价值**：\
  指导用户通&#x8FC7;**“弃权”**&#x64CD;作，向市场证明代币的**公平性**与**安全性**。这是 Solana 项目上线交易所或建立社区共识前的标准合规步骤。

{% hint style="success" %}
如果是在GTokenTool发行的代币，并已上传了logo，会自带这三个权限。如果是其他平台发行的代币，可能会带有2个权限或者1个权限。当然，不管你是在哪里创建发行的代币，都可以通过GTokenTool的工具放弃权限。
{% endhint %}

## 视频教程

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## 权限管理操作步骤

### 1. 进入“权限控制”

进入代币列表页面：[https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

连接好钱包，选择 Main 网络节点

<figure><img src="../../.gitbook/assets/image (504).png" alt=""><figcaption><p>连接钱包并选择主网</p></figcaption></figure>

### 2. 页面信息

<figure><img src="../../.gitbook/assets/image (505).png" alt=""><figcaption><p>输入代币信息并加载</p></figcaption></figure>

### 3.判断该代币是否拥有对应权限

如果代币的权限是按钮，则说明你拥有该代币对应的权限，就可以正常放弃权限。

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>权限未放弃效果</p></figcaption></figure>

如果代币的权限出现已放弃，说明你当前的钱包地址无此代币的对应权限，则无法放弃此权限，只能对拥有的权限进行操作。

<figure><img src="../../.gitbook/assets/image (509).png" alt=""><figcaption><p>已放弃效果</p></figcaption></figure>

### 4.选择需要放弃权限

点击对应的按钮，之后点击“`确定`”，就会弹出钱包页面，点击之后可完成权限放弃。

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>操作提示成功</p></figcaption></figure>

{% hint style="warning" %}
**提示**：需要对权限按钮有操作才能点击“确定”按钮，不然无法点击“确定”按钮。
{% endhint %}

## ❓常见问题 FAQ

### Q: 放弃代币权限后还能恢复吗？

**A:** 不能，一旦放弃权限，该操作永久生效，无法撤销。

### Q: 为什么要放弃权限？

**A:** 放弃权限可以提升项目透明度，增强社区信任，吸引更多投资者。

### Q: 放弃那些权限最重要？

**A:** 通常是 Mint（增发）和 Freeze（冻结）权限，确保代币供应和账户操作安全。

### Q: 放弃权限是否会影响代币交易？

**A:** 不会，代币正常交易和转账不会受到影响。

### 🤝 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **🐦 Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **📚 官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **💻 开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> ⚠️ 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
