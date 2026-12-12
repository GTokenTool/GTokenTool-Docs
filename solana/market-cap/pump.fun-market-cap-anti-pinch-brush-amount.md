---
description: 市值管理页面中「防夹刷量」模式的说明，包括代币作为手续费和闪电贷。
---

# 市值防夹刷量教程

**[打开工具](https://sol.gtokentool.com/zh-CN/market/jupMarket)** <!-- tool-cta -->

「防夹刷量」是「市值管理」页面上的一种运行模式，不是单独的网址。选择代币对、导入钱包、设置执行间隔和查看日志的步骤，与 [Jup市值管理机器人教程](jup-volume-bot.md) 相同。本篇只补充这个模式下多出来的字段。

可以从 Jup 入口 [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) 或 [Raydium 入口](raydium-volume-bot.md) 进入，再在「模式」中点选「防夹刷量」。

## 视频演示

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## 准备事项

1. 一台电脑或一部手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 先按 [Jup市值管理机器人教程](jup-volume-bot.md) 选好目标代币、基础代币、DEX，并导入钱包。
3. 导入的钱包需要自备 SOL，用于支付平台服务费、网络费和 Gas 优先费；买入时还要有足够的基础代币。
4. 费用与市值管理其他模式相同：每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL；另需支付网络费、Gas 优先费、交易场所费用与滑点。
5. 运行期间必须保持当前页面打开。

## 操作步骤

### 1. 进入市值管理，选好代币、DEX 和钱包

打开 [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)（默认 DEX 为 PumpFun AMM），或使用 [Raydium 入口](raydium-volume-bot.md)。点击右上角的 **Connect**，并确认网络为 **Solana Mainnet**。本文截图均为未连接钱包时的空状态。

在「代币对」中选择目标代币和基础代币，在「DEX 选择」中选对底池，再在「钱包列表」中点击「导入钱包」。这些步骤的截图和完整说明见主教程。

### 2. 选择「防夹刷量」并核对字段

在「模式」中点选「防夹刷量」。金额选项与「拉盘」相同，默认是「固定」0.01 SOL，也可以选「全部」「随机」「随机百分比」。执行间隔（秒）默认 0 到 1，滑点 (%) 默认 10，GAS 默认选中「默认」且数值为 500000。

页面提示可以在「防夹刷量」时把 GAS 调低；如果已被夹，可以把 GAS 提高到 200 万至 300 万。请按实际情况调整，不要只沿用默认值。

高级设置默认关闭：多线程、多币同刷、代币作为手续费、闪电贷、刷单轮数。其中，「代币作为手续费」和「闪电贷」是防夹刷量相对拉盘多出来的选项。高级设置的说明是：「可选功能都收在这里，默认折叠；不需要就别动它。」

<figure><img src="../../.gitbook/assets/d8-jup-anti.png" alt="防夹刷量模式：金额、执行参数，以及代币作为手续费和闪电贷"><figcaption><p>选择「防夹刷量」。高级设置中可见「代币作为手续费」和「闪电贷」，默认关闭</p></figcaption></figure>

### 3. 点击「开始」，保持页面打开

在「运行日志」中点击「开始」，需要结束时点击「停止」。未选择代币时，「当前价格」可能显示为 $ NaN。右侧显示「费用: 0.001 SOL」。运行期间请保持当前页面打开。本文没有执行结果截图。

<figure><img src="../../.gitbook/assets/d10-jup-logs.png" alt="运行日志：开始、停止、费用 0.001 SOL"><figcaption><p>点击「开始」。费用为 0.001 SOL</p></figcaption></figure>

## 结果与注意事项

* 「防夹刷量」是同一页上的模式，不是单独的工具，也没有单独的网址。
* 买入滑点不要设得过高，买入也不要过快。即使使用了「代币作为手续费」或「闪电贷」，实际风险仍取决于滑点和单笔金额。
* 每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL；另需支付网络费、Gas 优先费、交易场所费用与滑点。
* 运行期间必须保持当前页面打开。每一笔都是真实的链上交易。
* 当前页面表单和帮助中没有 Token2022、Ultra、GMGN、RPC 或智能滑点相关文案。本文也不再沿用旧教程里「主要交易 PUMP 内盘」这类现网页面上没有的结束语。

## 常见问题

### Q: 「防夹刷量」和「刷交易量」有什么区别？

**A:** 「刷交易量」按买入概率和卖出概率下单，并使用买入金额区间、卖出金额百分比和「卖出代币最小阈值（）」。「防夹刷量」的金额选项与「拉盘」相同，并额外提供「代币作为手续费」和「闪电贷」。两种模式都在同一个「市值管理」页面上。

### Q: 必须从 Jup 入口才能用防夹刷量吗？

**A:** 不是。Raydium 入口同样可以选「防夹刷量」。页内说明曾写防夹刷量只在聚合器入口出现，但现网两个入口都能看到这个模式。

### Q: 费用是多少？关闭页面会怎样？

**A:** 每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL，另加网络费、优先费、场所费用与滑点。离开当前页面后，任务会停止，不会有服务器继续下单。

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
