---
description: Sui 链创建 Cetus 流动性池：选择代币对、初始价格与加池数量。
---

# Sui链创建 Cetus 稳定池教程

**[打开工具](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)** <!-- tool-cta -->

GTokenTool 的创建流动性工具可以在 Cetus 上为代币创建流动性池：先连接钱包并选好基础代币与报价代币，填入初始价格和加池数量，确认后在钱包中签名即可完成建池并注入流动性。

平台服务费为 **1 SUI / 笔**，Cetus 官方建池费用与网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包内准备 **两种代币**（基础代币与报价代币）及足够的 SUI。
3. 确认钱包里两种代币余额都足够，否则会添加失败。

## 操作步骤

### 1. 打开创建流动性并连接钱包

创建流动性：[https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

右上角确认网络为「主网」，点击「连接钱包」，建议使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 选择基础代币与报价代币

* **基础代币**：选择你发行或要加池的代币（连接钱包后从钱包代币中选择）；
* **报价代币**：点击报价代币下拉，选择 SUI、USDC 或 USDT。

<figure><img src="../.gitbook/assets/sui-cetus-step2.png" alt="选择代币对"><figcaption><p>代币对：基础代币与报价代币</p></figcaption></figure>

### 3. 设置初始价格

「开盘价格」表示 1 个基础代币等于多少个报价代币，例如填 `0.001` 表示 1 个基础代币定价 0.001 个报价代币。

<figure><img src="../.gitbook/assets/sui-cetus-step3.png" alt="设置初始价格"><figcaption><p>开盘价格：1 个基础代币对应的报价代币数量</p></figcaption></figure>

### 4. 填写加池数量

填写报价代币数量，基础代币数量会按初始价格自动计算；也可以使用 20% / 50% / 80% / 100% 快捷比例。

<figure><img src="../.gitbook/assets/sui-cetus-step4.png" alt="填写加池数量"><figcaption><p>加池数量：填写报价代币数量，基础代币自动计算</p></figcaption></figure>

### 5. 点击「创建」并签名

核对代币对、初始价格与数量，以及页面显示的「费用 1 SUI」，点击创建按钮，在钱包中确认交易并支付建池费用。

<figure><img src="../.gitbook/assets/sui-cetus-step5.png" alt="创建与费用"><figcaption><p>核对费用 1 SUI，点击按钮并在钱包签名</p></figcaption></figure>

## 结果与注意事项

* 页面显示交易哈希，且能在 Suiscan / Cetus 查到池子，即表示建池成功。
* 初始价格决定池子的开盘价，提交前请核对；建池后价格由池子交易决定。
* 需要两种代币都有足够余额，任一不足都会失败。
* 平台服务费为 **1 SUI / 笔**，Cetus 官方建池费用与网络 Gas 另付，以页面提示为准。

## 常见问题

### Q: 创建的是哪种池子？

**A:** 本工具在 Cetus 上创建流动性池；页面会显示当前费用与支持的代币对。

### Q: 初始价格怎么填？

**A:** 填 1 个基础代币等于多少个报价代币。例如 1 个基础代币定价 0.01 USDT，就填 0.01。

### Q: 建池失败怎么办？

**A:** 常见原因是两种代币余额不足、初始价格异常或网络拥堵；补齐余额、检查参数后重试。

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
