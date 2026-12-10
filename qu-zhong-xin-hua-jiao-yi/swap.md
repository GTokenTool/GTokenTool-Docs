---
description: 在主流的 DEX 上把一种代币兑换成另一种，含授权、滑点与价格影响检查。
---

# 兑换

GTokenTool 主站目前不提供单独的兑换页。日常兑换代币，可以直接在 PancakeSwap、Uniswap 等 DEX 上完成。这篇以 BSC 上的 PancakeSwap 为例，步骤同样适用于其它 EVM 链上的 DEX。

## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)）。
2. 钱包里准备原生币支付 Gas。
3. 要兑换的两个代币合约地址，避免选到同名假币。
4. 确认交易对的池子深度。池子太小、金额太大时，价格影响会很高。
5. 如果代币带转账税，提前把滑点调高，并先小额测试。

## 操作步骤

### 1. 打开 DEX 兑换页面并连接钱包

打开 [PancakeSwap 兑换页](https://pancakeswap.finance/swap?chain=bsc)，在右上角点 `Connect Wallet` 连接钱包。Uniswap 用户打开 [app.uniswap.org/swap](https://app.uniswap.org/swap)。

确认页面显示的网络与你要交易的链一致。

<figure><img src="../.gitbook/assets/evm-swap-pancake.png" alt=""><figcaption><p>PancakeSwap 兑换页：选择 FROM / TO 两个代币，检查滑点后兑换</p></figcaption></figure>

### 2. 选择 FROM 和 TO 代币

* **FROM**：你手里要卖出的代币。
* **TO**：你想要买到的代币。

点代币选择框，粘贴代币合约地址搜索并选择。第一次交易某个代币时，列表里可能没有，直接按合约地址导入。

### 3. 输入兑换数量

在 FROM 输入数量，页面会自动估算能收到多少 TO，并显示价格影响（Price Impact）。价格影响过高时先减小金额，或换一个更深的池子。

### 4. 设置滑点并授权

点 `Slippage Tolerance` 设置滑点。普通代币用自动值即可；带转账税的代币需要把滑点调到能覆盖税率，否则交易会失败。

首次卖出某个代币需要先 `Approve` 授权，授权完成后再点兑换。

### 5. 确认兑换

核对两个代币、数量、最小收到数量和 Gas，在钱包里确认交易。成功后代币会进入你的钱包；如果长时间没到账，可以用交易哈希在区块浏览器查询。

## 结果与注意事项

* 实际到账数量受滑点、池子深度和代币税率影响，确认页显示的是当前估算值。
* 价格影响越大，成交价越差；大额兑换建议拆成几笔，或选择流动性更深的池子。
* 带转账税、回调或黑名单机制代币，可能在兑换时被扣税或直接失败，先小额测试。
* 授权只给当前 DEX 路由使用；不需要时可以在钱包或授权管理工具里撤销。
* 每一步都要付 Gas；网络拥堵时 Gas 会升高。

## 常见问题

### Q: 兑换收平台费吗？

**A:** GTokenTool 不收兑换平台费。费用来自 DEX 的流动性手续费（通常包含在报价里）、代币本身的转账税和链上 Gas。

### Q: 为什么收到的数量比预估少？

**A:** 可能是滑点、价格波动、池子深度不足，或代币在转账时扣了税。把滑点调到合适范围并先小额测试。

### Q: 第一次兑换为什么要授权？

**A:** ERC-20 代币默认不允许合约直接动你的余额，首次通过某个 DEX 兑换时需要先授权；后续再兑换同一代币一般不用重复授权。

### Q: 兑换失败了怎么办？

**A:** 先看钱包/区块浏览器的报错。常见原因是滑点过低、余额不足、Gas 不够或代币限制交易；调整后重试，不要盲目提高 Gas。

### Q: 能在手机钱包里兑换吗？

**A:** 可以。用钱包内置的 DApp 浏览器打开 PancakeSwap 或 Uniswap，连接钱包后按同样步骤操作。

## 连接 GTokenTool

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/GTokenTool/GTokenTool-Docs)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
