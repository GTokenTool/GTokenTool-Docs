---
description: Sui 链 Cetus 添加和移除流动性：在已有池子中增减仓位。
icon: droplet
---

# Sui链 cetus 添加和移除流动性教程

本文演示在 Cetus 已有的流动池中添加或移除流动性。操作前请确认钱包已连接到正确的网络，且余额足够支付 Gas。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Sui 钱包并完成备份：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Sui Wallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包切换到主网，并准备足够的 SUI 支付 Gas。
3. 准备要添加流动性的代币，或已在池子中持有仓位。

## 操作步骤

### 1. 查看池子

打开 [https://app.cetus.zone/pools](https://app.cetus.zone/pools)：

{% embed url="https://app.cetus.zone/pools" %}

输入指定的代币地址，并点击「所有池」：

<figure><img src="../.gitbook/assets/image (465).png" alt=""><figcaption></figcaption></figure>

可以查询到创建的池子信息，点击该条目进入池子详情页：

<figure><img src="../.gitbook/assets/image (464).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (466).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. 增加流动性

一般直接使用默认滑点即可。选择要添加的流动性数额，点击添加流动性，在弹出的钱包中确认交易后即可完成添加。

<figure><img src="../.gitbook/assets/image (469).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. 移除流动性

一般直接使用默认滑点，可以选择指定移除数量（想收回的代币数量），也可以按百分比移除。

选择完成后点击下方按钮，在钱包中确认交易后即可完成移除。

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## 结果与注意事项

* 钱包确认交易后，添加或移除会立即上链；可在 Cetus 池子页面查看仓位变化。
* 请确认钱包网络与池子网络一致，并保证余额足够支付 Gas。
* 本流程在 Cetus 第三方平台完成，滑点、手续费等级与规则以 Cetus 页面提示为准。
* 移除流动性前请确认数量与百分比，链上交易确认后不可撤销。

## 常见问题

### Q: 添加流动性失败怎么办？

**A:** 常见原因是余额不足、网络不一致或滑点设置过低；补齐余额、切换网络或适当调高滑点后重试。

### Q: 可以只移除一部分流动性吗？

**A:** 可以。支持按指定数量或百分比移除。

### Q: 为什么收到的代币数量与预期不同？

**A:** 受池子价格与滑点影响，实际到账以链上交易结果为准。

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
