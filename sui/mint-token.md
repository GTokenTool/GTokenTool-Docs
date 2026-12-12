---
description: Sui 链铸造代币：在管理代币页给已发行代币增发。
---

# Sui链铸造代币教程

**[打开工具](https://sui.gtokentool.com/zh-CN/Token/management)** <!-- tool-cta -->

GTokenTool 的 Sui 代币管理页内置铸造功能：打开「管理代币」，搜索或选择代币后，直接切换到「铸造代币」标签即可增发，不需要再进入其他页面。可以给多个地址一次增发，适合奖励分发与补充流动性。

平台服务费为 **1 SUI / 笔**（以页面显示为准），网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包内至少准备 **2 SUI**：服务费 1 SUI，另需覆盖网络 Gas。
3. 当前钱包需要持有该代币的增发权限（TreasuryCap）。

## 操作步骤

### 1. 打开管理代币并连接钱包

管理代币：[https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

右上角确认网络为「主网」，点击「连接钱包」，建议使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 搜索或选择代币

在「搜索代币」输入代币地址，点击「搜索」；也可以直接在「我的代币」里点击要操作的代币。

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="搜索或选择代币"><figcaption><p>搜索代币或从「我的代币」选择</p></figcaption></figure>

### 3. 切换到「铸造代币」并填写地址与数量

选中代币后，点击页面上方的「铸造代币」标签。在编辑区按行填写「地址,数量」，也可以点「上传文件」导入；数量可以点「自动添加数量」统一补齐。

<figure><img src="../.gitbook/assets/sui-manage-mint-action.png" alt="管理代币操作"><figcaption><p>管理代币：对应标签页操作区</p></figcaption></figure>

### 4. 点击「铸造」并在钱包确认

核对地址与数量（注意代币精度），点击铸造按钮，在钱包弹窗中确认交易并支付费用。

### 5. 查看结果

交易成功后页面会显示交易哈希，点击哈希可以前往 Suiscan 查看交易与增发结果。

## 结果与注意事项

* 页面显示交易哈希，且能在 Suiscan 查到该笔交易，即表示增发成功。
* 只有持有增发权限（TreasuryCap）的钱包才能铸造；权限已放弃或转出时无法操作。
* 增发数量按代币精度换算，填写前请核对精度，避免多发或少发。
* 服务费以页面显示为准（当前 1 SUI / 笔），网络 Gas 另付。

## 常见问题

### Q: 铸造入口在哪里？

**A:** 打开「管理代币」，搜索或选择代币后，点击页面上方的「铸造代币」标签即可，无需进入单独页面。

### Q: 可以给多个地址一次增发吗？

**A:** 可以。按行填写「地址,数量」，每行一个地址，一次签名完成。

### Q: 为什么铸造按钮不可用？

**A:** 常见原因是未选择代币、未连接钱包，或当前钱包没有该代币的增发权限。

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
