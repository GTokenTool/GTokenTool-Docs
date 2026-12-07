---
description: 从 Raydium 入口进入同一套市值管理工具，默认 DEX 为 Raydium AMM。
icon: robot
---

# Raydium市值管理机器人教程

Raydium 入口打开的是同一套「市值管理」工具，只是左侧导航为 Raydium，右侧栏为「本模块 · Raydium 专区」，默认 DEX 为 Raydium AMM。页面标题仍是「市值管理」，四种模式、钱包列表和运行日志与 Jup 入口相同。完整的代币对、模式和费用说明，见 [Jup市值管理机器人教程](jup-volume-bot.md)。

旧地址 `https://sol.gtokentool.com/zh-CN/market/marketManagement` 会重定向到 Jup 入口（`/zh-CN/market/jupMarket`），不是单独的一套工具。

## 视频演示

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## 准备事项

1. 一台电脑或一部手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 目标代币地址，以及要执行交易的钱包。
3. 导入的钱包需要自备 SOL，用于支付平台服务费、网络费和 Gas 优先费；买入时还要有足够的基础代币。
4. 费用与 Jup 入口相同：每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL；另需支付网络费、Gas 优先费、交易场所费用与滑点。
5. 运行期间必须保持当前页面打开。

## 操作步骤

### 1. 从 Raydium 入口进入市值管理

打开 Raydium 入口：[https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

确认左侧导航为 Raydium，右侧栏为「本模块 · Raydium 专区」，「DEX 选择」默认为 Raydium AMM。点击右上角的 **Connect**，并确认网络为 **Solana Mainnet**、语言为中文。本文截图均为未连接钱包时的空状态。

<figure><img src="../../.gitbook/assets/raydium-enter.png" alt="从 Raydium 入口进入市值管理，默认 DEX 为 Raydium AMM"><figcaption><p>Raydium 入口的页面标题仍是市值管理，默认 DEX 为 Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/e2-raydium-token.png" alt="代币对，DEX 选择默认为 Raydium AMM"><figcaption><p>与 Jup 入口相同的代币对区域，只是默认 DEX 为 Raydium AMM</p></figcaption></figure>

页面上没有 RaydiumV2、RaydiumV3 或单独的「池子类型」控件。如需在 Raydium 家族里换池，请在「DEX 选择」中改选 Raydium AMM、Raydium CPMM 或 Raydium CLMM。完整的 11 项列表，以及页内说明里「Raydium Auto」与下拉菜单不一致的情况，见 [Jup市值管理机器人教程](jup-volume-bot.md)。

### 2. 选择代币对、导入钱包并设置模式

与主教程相同：在「代币对」中选择目标代币和基础代币，在「钱包列表」中点击「导入钱包」，再选择拉盘、砸盘、刷交易量或防夹刷量。「使用必看」提示同样适用：滑点不宜过高，买入不宜过快；如果有多个底池，请选择相应的 DEX。

拉盘的逐步示例见 [Jup市值管理机器人教程](jup-volume-bot.md)。砸盘与多线程见 [市值多线程快速砸盘教程](market-cap-multi-threaded-rapid-market-dumping.md)。防夹刷量见 [Jup市值防夹刷量教程](pump.fun-market-cap-anti-pinch-brush-amount.md)。若代币在 Bonk 场所，见 [Letsbonk代币使用Jup市值教程](jup-market-cap-management-robot-letsbonk.md)。

### 3. 点击「开始」，保持页面打开

「运行日志」中的按钮同样是「开始」「停止」「清空日志」「查流动性池」，右侧显示「费用: 0.001 SOL」。点击「开始」后请保持当前页面打开，需要结束时点击「停止」。本文没有执行结果截图，也没有点击「查流动性池」或「全部卖出」。

<figure><img src="../../.gitbook/assets/e9-raydium-logs.png" alt="运行日志：开始、停止、费用 0.001 SOL"><figcaption><p>Raydium 入口的运行日志与 Jup 入口相同，费用为 0.001 SOL</p></figcaption></figure>

## 结果与注意事项

* 这是同一套「市值管理」工具的 Raydium 入口，不是另一套产品。默认 DEX 是 Raydium AMM，而不是 PumpFun AMM。
* 页面上没有 RaydiumV2、RaydiumV3 或单独的「池子类型」控件。
* 每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL；另需支付网络费、Gas 优先费、交易场所费用与滑点。
* 运行期间必须保持当前页面打开。每一笔都是真实的链上交易。

## 常见问题

### Q: marketManagement 这个旧地址现在指向哪里？

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` 会重定向到 Jup 入口 `https://sol.gtokentool.com/zh-CN/market/jupMarket`。若要从 Raydium 入口进入并默认选中 Raydium AMM，请使用 `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`。

### Q: 还可以选 Raydium V2 或 V3 吗？

**A:** 现网页面上没有 RaydiumV2、RaydiumV3 或单独的「池子类型」控件。请在「DEX 选择」中直接选择 Raydium AMM、Raydium CPMM 或 Raydium CLMM。

### Q: 费用和模式跟 Jup 教程一样吗？

**A:** 一样。四种模式、钱包列表、运行日志和费用都在同一个页面上。完整步骤见 [Jup市值管理机器人教程](jup-volume-bot.md)。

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
