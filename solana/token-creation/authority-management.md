---
description: 放弃 Solana 代币的增发、冻结和元数据更新权限。放弃后无法恢复。
---

# Solana权限管理（增发、冻结、弃权）

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)** <!-- tool-cta -->

本教程说明如何通过 GTokenTool 放弃 Solana 代币的三项权限：增发、冻结和元数据更新。放弃后，代币的这几项设置就固定下来，项目方也无法再改动，这是很多项目在上线交易或建立社区信任前会做的一步。

* **放弃增发权限**：锁定总供应量，之后无法再增发代币。
* **放弃冻结权限**：之后无法再冻结任何持有者的代币。
* **放弃更新权限**：锁定代币信息（名称、图标等），之后无法再修改。

{% hint style="success" %}
在 GTokenTool 发行并上传了 Logo 的代币，会带有这三项权限；在其他平台发行的代币，可能只带有两项或一项。不论代币在哪里创建，都可以用 GTokenTool 放弃权限。
{% endhint %}

## 视频教程

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## 准备事项

1. 持有该代币对应权限的 Solana 钱包。只有当前持有权限的钱包才能签名放弃。
2. 钱包内准备足够的 SOL 支付费用（页面显示服务费为 0.05 SOL）。
3. 要操作的代币地址。

## 操作步骤

### 1. 进入“放弃权限”页面并连接钱包

打开权限管理页面：[https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

连接钱包，并在网络节点中选择 **Main**（主网）。

<figure><img src="../../.gitbook/assets/image (504).png" alt=""><figcaption><p>连接钱包并选择主网</p></figcaption></figure>

### 2. 输入代币地址并加载

在“代币地址”中填入代币地址并加载。页面会显示代币信息（名称、代币标准、总供应量），下方的“权限控制”区域会列出放弃冻结权限、放弃增发权限、放弃更新权限三项。

<figure><img src="../../.gitbook/assets/image (505).png" alt=""><figcaption><p>输入代币信息并加载</p></figcaption></figure>

### 3. 判断是否拥有对应权限

如果某项权限显示为可操作的开关按钮，说明当前钱包拥有这项权限，可以放弃。

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>权限未放弃效果</p></figcaption></figure>

如果某项权限显示“已放弃”，说明当前钱包没有这项权限，无法操作。你只能对自己拥有的权限进行操作。

<figure><img src="../../.gitbook/assets/image (509).png" alt=""><figcaption><p>已放弃效果</p></figcaption></figure>

### 4. 选择要放弃的权限并确认

打开要放弃的权限对应的开关，然后点击确认按钮（当前界面为“确认并签名”），钱包会弹出交易确认。在钱包中确认后，页面会提示操作成功。

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>操作提示成功</p></figcaption></figure>

{% hint style="warning" %}
需要至少打开一项权限开关，确认按钮才能点击。
{% endhint %}

## 结果与注意事项

* 页面提示操作成功后，重新加载代币，对应权限会显示为“已放弃”。
* 放弃权限永久生效，无法撤销。操作前请确认没有选错。
* 放弃权限不影响代币的正常交易和转账。

## 常见问题

### Q: 放弃代币权限后还能恢复吗？

**A:** 不能。一旦放弃，该操作永久生效，无法撤销。

### Q: 为什么要放弃权限？

**A:** 放弃权限可以提升项目透明度，增强社区信任。

### Q: 放弃哪些权限最重要？

**A:** 通常是 Mint（增发）和 Freeze（冻结）权限，用来确保代币供应和持有者账户的安全。

### Q: 放弃权限会影响代币交易吗？

**A:** 不会，代币的正常交易和转账不受影响。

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
