---
description: 在 Uniswap V2 为代币交易对添加流动性
icon: droplet
---

# Uniswap添加流动性教程

Uniswap 是以太坊上最常用的去中心化交易所。这篇按 Uniswap V2 的标准流程，把代币和 ETH（或其他代币）组成交易对并添加流动性。

## 准备事项

1. 一个 EVM 钱包（如 MetaMask），并准备好要添加的两种资产。
2. 钱包里有足够的 ETH 支付 Gas。
3. 确认代币合约地址，避免选到同名假币。
4. Uniswap V2 的流动性页面。

## 操作步骤

### 1. 打开 Uniswap 创建流动性页面，连接钱包

[点击进入 Uniswap 添加流动性页面](https://app.uniswap.org/positions/create/v2)

打开后点击右上角连接钱包。

<figure><img src=".gitbook/assets/image (404).png" alt=""><figcaption><p>打开 Uniswap</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (395).png" alt=""><figcaption><p>连接钱包</p></figcaption></figure>

### 2. 选择 V2

V2 是 Uniswap 的老版本，界面和操作都比较简单，适合第一次添加流动性。

### 3. 输入交易对地址

分别选择或粘贴两种代币的合约地址，组成要提供流动性的交易对。

### 4. 输入需要添加的数量

按页面提示输入两种代币的数量，系统会按当前池子比例计算另一边需要多少。

### 5. 审查并创建

点击「审查」，确认无误后点击「创建」，最后在钱包里确认交易。

<figure><img src=".gitbook/assets/image (403).png" alt="" width="375"><figcaption><p>输入数量</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>钱包确认</p></figcaption></figure>

## 结果与注意事项

* 添加成功后你会获得 LP Token，并按比例赚取该交易对的手续费。
* 首次为某个代币添加流动性，通常需要先做一次授权（Approve），再确认添加。
* 赎回时按当前比例取回两种代币，数量可能和存入时不同，这就是无常损失。
* 每一步都要支付 Gas；提交前先在钱包里核对金额和合约地址。

## 常见问题

### Q: 添加流动性后，我的资产会如何变化？

**A:** 你会获得 LP Token，同时按比例赚取该交易对的交易手续费（通常 0.3%）。收益会自动累积到流动性池中，赎回时一并提取。

### Q: 为什么添加流动性按钮是灰色的？

**A:** 可能原因：

* 未连接钱包（如 MetaMask）。
* 代币余额不足。
* 未授权合约使用代币。
* 输入数量为 0 或无效。

### Q: 为什么赎回的代币数量比存入时少？

**A:** 可能是由于无常损失或代币价格波动。若一种代币价格大幅上涨，赎回时会获得更多贬值代币和更少升值代币。

### Q: 添加流动性后可以随时退出吗？

**A:** 可以，但需支付 Gas 费。退出时按当前比例赎回两种代币（可能包含累积的手续费收益）。

### Q: 为什么交易对中一个代币显示「-」？

**A:** 可能是新代币或缺乏流动性。需谨慎参与，此类池可能存在极高风险。

## 连接 GTokenTool

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
