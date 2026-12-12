---
description: Sui 链更新代币信息：在管理代币页修改名称、符号与 Logo。
---

# Sui链更新代币信息教程

**[打开工具](https://sui.gtokentool.com/zh-CN/Token/management)** <!-- tool-cta -->

GTokenTool 的 Sui 代币管理页内置「更改信息」功能：打开「管理代币」，搜索或选择代币后，切换到「更改信息」标签即可修改名称、符号、Logo 与简介，不需要再进入其他页面。能否修改取决于代币是否保留元数据修改权限。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包内准备少量 SUI 支付网络 Gas。
3. 当前钱包需持有该代币的元数据修改权限。

## 操作步骤

### 1. 打开管理代币并连接钱包

管理代币：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角确认网络为「主网」，点击「连接钱包」，建议使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 搜索或选择代币

在「搜索代币」输入代币地址点击「搜索」，或直接在「我的代币」里点击要修改的代币。选中后，基本信息区会显示代币名称、创建地址、发行总量与各项权限。

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="搜索或选择代币"><figcaption><p>搜索代币或从「我的代币」选择</p></figcaption></figure>

### 3. 切换到「更改信息」

点击页面上方的「更改信息」标签。如果代币的「元数据修改权」显示为未持有，该标签不会出现，无法修改。

### 4. 修改信息并确认

在「更改信息」中修改需要更新的内容（名称、符号、Logo、简介等），核对后点击确认，在钱包弹窗中签名并支付 Gas。

### 5. 查看结果

交易成功后页面会显示交易哈希，点击哈希可以前往 Suiscan 查看更新结果。

## 结果与注意事项

* 页面显示交易哈希，且能在 Suiscan 查到，即表示更新成功。
* 能否修改取决于代币的元数据权限；权限已放弃或转出时，页面不会显示「更改信息」。
* 名称、符号等元数据会同步到钱包与区块浏览器的展示，修改后可能需要刷新缓存。
* 需支付网络 Gas，具体以页面提示为准。

## 常见问题

### Q: 更改信息入口在哪里？

**A:** 打开「管理代币」，选择代币后点击「更改信息」标签即可；若没有该标签，说明当前钱包不持有元数据修改权。

### Q: 可以修改哪些信息？

**A:** 通常包括名称、符号、Logo 与简介，具体以「更改信息」表单里可编辑的字段为准。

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
