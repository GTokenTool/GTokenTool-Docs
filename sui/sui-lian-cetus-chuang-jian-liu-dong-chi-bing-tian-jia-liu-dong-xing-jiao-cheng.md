---
description: Sui 链 Cetus 创建流动池：CLMM 池创建并注入初始流动性。
icon: droplet
---

# Sui链 cetus 创建流动池并添加流动性教程

Cetus 是 Sui 生态中较大的去中心化交易所（DEX），采用类似 Uniswap V3 的机制，核心协议为 CLMM（集中流动性做市商）。本文演示在 Cetus 上创建流动池并注入初始流动性的完整流程。

注意：Cetus 无法创建 AMM 资金池，只能创建 CLMM 资金池。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Sui 钱包并完成备份：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Sui Wallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包内准备足够的 SUI 支付 Gas。
3. 准备要组成代币对的两种代币，并确认余额足够注入初始流动性。

<figure><img src="../.gitbook/assets/image (443).png" alt=""><figcaption></figcaption></figure>

## 操作步骤

### 1. 连接钱包

打开 Cetus 官网：[https://app.cetus.zone/](https://app.cetus.zone/)，点击右上角「连接钱包」按钮。

<figure><img src="../.gitbook/assets/image (448).png" alt=""><figcaption></figcaption></figure>

选择你使用的钱包 App：

<figure><img src="../.gitbook/assets/image (447).png" alt=""><figcaption></figcaption></figure>

连接成功后，右上角会显示钱包地址。点击左上角的 **Earn** → **Pools**，或直接打开 [https://app.cetus.zone/pools](https://app.cetus.zone/pools)：

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/image (449).png" alt=""><figcaption></figcaption></figure>

### 2. 进入创建池子页面

<figure><img src="../.gitbook/assets/image (450).png" alt=""><figcaption></figcaption></figure>

### 3. 选择代币对

<figure><img src="../.gitbook/assets/image (452).png" alt=""><figcaption></figcaption></figure>

编辑代币对：点击想更改的代币即可选择其他代币，输入代币地址可以查找；示例选择 SUI 与 GToken（自建代币）。

<figure><img src="../.gitbook/assets/image (453).png" alt=""><figcaption></figcaption></figure>

选择完成后点击 continue 进入下一步：

<figure><img src="../.gitbook/assets/image (456).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (457).png" alt=""><figcaption></figcaption></figure>

### 4. 选择存款数额并打入代币到池子

指定存款数额，这部分代币会在创建完成时打入池子：

<figure><img src="../.gitbook/assets/image (458).png" alt=""><figcaption></figcaption></figure>

点击创建：

<figure><img src="../.gitbook/assets/image (459).png" alt=""><figcaption></figcaption></figure>

核对刚刚设置的池子信息，确认无误后点击按钮：

<figure><img src="../.gitbook/assets/image (461).png" alt=""><figcaption></figcaption></figure>

点击后会弹出钱包交易确认：

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

确认交易后即可完成池子的创建和流动性添加：

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. 查询新建的池子

回到第一步的页面，输入代币地址并点击「所有池」。Cetus 前端一般需要约 3 分钟显示新池子：

<figure><img src="../.gitbook/assets/image (465).png" alt=""><figcaption></figcaption></figure>

可以查到刚刚创建的池子信息：

<figure><img src="../.gitbook/assets/image (464).png" alt=""><figcaption></figcaption></figure>

## 结果与注意事项

* 确认交易后池子即创建成功，流动性会在交易确认时注入。
* Cetus 只能创建 CLMM 池；如需 AMM 池，请使用其他平台。
* 新建池子在前端显示可能有约 3 分钟延迟，属正常现象。
* 本流程在 Cetus 第三方平台完成，Gas 与建池规则以 Cetus 页面提示为准。

## 常见问题

### Q: 为什么创建不了 AMM 池？

**A:** Cetus 只支持 CLMM 集中流动性池，不支持传统 AMM 池；需要 AMM 池请使用支持 AMM 的平台。

### Q: 建池后前端看不到池子？

**A:** Cetus 前端有约 3 分钟延迟，稍等后重新搜索代币地址即可。

### Q: 存款数额会立刻进入池子吗？

**A:** 会。创建交易确认时，指定数额的代币会一并打入池子。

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
