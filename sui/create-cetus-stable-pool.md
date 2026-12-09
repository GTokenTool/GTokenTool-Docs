---
description: Sui 链创建 Cetus 稳定池：为代币对注入初始流动性。
icon: gauge
---

# Sui链创建 Cetus 稳定池教程

GTokenTool 的创建流动性工具可以在 Cetus 上为代币创建稳定池：先选基础代币与报价代币，填入初始价格和数量，确认后在钱包中签名即可完成建池并注入流动性。

建池费用由 Cetus 官方收取，另需支付平台服务费与网络 Gas，具体以页面提示为准。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Suiet 钱包或 Sui Wallet 插件：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Suiwallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 没有安装这两个钱包时，欧易 Web3 钱包也支持。
3. 钱包内至少准备 **2 SUI**，另需覆盖建池费用与网络 Gas。
4. 准备基础代币与报价代币，并确认钱包里两种代币都足够，否则建池会失败。

## 操作步骤

### 1. 连接钱包

创建流动性：[https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

进入创建流动性页面，右上角确认网络为「主网」，点击「连接钱包」，建议使用 Suiet 钱包。

<figure><img src="../.gitbook/assets/sui-create-pool.png" alt=""><figcaption><p>连接钱包（右上角确认主网）</p></figcaption></figure>

### 2. 选择基础代币

选择基础代币后，下方会显示基础代币的余额。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-26_18-07-00.png" alt=""><figcaption><p>选择基础代币</p></figcaption></figure>

### 3. 选择报价代币

选择报价代币后，下方会显示报价代币的余额。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-26_18-12-45.png" alt=""><figcaption><p>选择报价代币</p></figcaption></figure>

### 4. 设置初始价格

初始价格表示 1 个基础代币等于多少个报价代币。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-26_18-13-53.png" alt=""><figcaption><p>设置初始价格</p></figcaption></figure>

### 5. 填写加池的报价代币数量

填写报价代币数量后，系统会按初始价格自动计算基础代币数量。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-26_18-15-51.png" alt=""><figcaption><p>填写加池的报价代币数量</p></figcaption></figure>

### 6. 点击「创建」并确认

弹出钱包后点击确认。交易成功后页面会显示交易哈希，点击哈希可以跳转区块链浏览器查看交易：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-26_18-23-28.png" alt=""><figcaption><p>创建稳定池成功</p></figcaption></figure>

## 结果与注意事项

* 页面显示交易哈希，且能在浏览器查到该笔交易，即表示建池成功。
* 初始价格决定池子的开盘价，提交前请核对；建池后价格由池子交易决定。
* 建池需要两种代币都有足够余额，任一不足都会失败。
* Cetus 建池费用由官方收取，另需平台服务费与网络 Gas，以页面提示为准。

## 常见问题

### Q: 什么是稳定池？

**A:** 稳定池适合价格锚定的代币对（如稳定币之间），采用更平缓的价格曲线，降低交易滑点。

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
