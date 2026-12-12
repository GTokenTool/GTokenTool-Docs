---
description: 在市值管理页面的 DEX 选择中选用 Bonk。现网没有单独的 Letsbonk 界面。
hidden: true
---

# Letsbonk代币使用Jup市值教程

**[打开工具](https://sol.gtokentool.com/zh-CN/market/jupMarket)** <!-- tool-cta -->

如果你要交易的代币在 Bonk 场所，仍使用同一个「市值管理」页面。在「DEX 选择」中选「Bonk」即可。现网下拉菜单里没有 Letsbonk 或 LetsBonk 这个名称，也没有单独的 Letsbonk 界面。

完整步骤（选择代币对、导入钱包、四种模式、费用和运行日志）见 [Jup市值管理机器人教程](jup-volume-bot.md)。本篇只说明如何选到 Bonk。

## 视频演示

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## 准备事项

1. 一台电脑或一部手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 目标代币地址，以及要执行交易的钱包。请确认该代币的底池在 Bonk。
3. 费用与市值管理其他选项相同：每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL；另需支付网络费、Gas 优先费、交易场所费用与滑点。
4. 运行期间必须保持当前页面打开。

## 操作步骤

### 1. 进入市值管理页面

打开 [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)。左侧导航为「市值」，默认 DEX 为 PumpFun AMM。也可以从 [Raydium 入口](raydium-volume-bot.md) 进入。点击右上角的 **Connect**，并确认网络为 **Solana Mainnet**。本文截图均为未连接钱包时的空状态。

<figure><img src="../../.gitbook/assets/jup-enter.png" alt="市值管理页面，默认 DEX 为 PumpFun AMM"><figcaption><p>进入市值管理页面。这不是单独的 Letsbonk 界面</p></figcaption></figure>

### 2. 在「DEX 选择」中选「Bonk」

在「代币对」中打开「DEX 选择」。下拉菜单共 11 项，其中有「Bonk」，没有 Letsbonk 或 LetsBonk。完整列表为：Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、PUMP、PumpFun AMM、BoopFun、Moonit、Meteora、Orca、Believe。

选中「Bonk」后，再选择目标代币和基础代币，在「钱包列表」中点击「导入钱包」，并设置拉盘、砸盘、刷交易量或防夹刷量。这些步骤与主教程相同，此处不再重复粘贴。

<figure><img src="../../.gitbook/assets/d9-jup-dex.png" alt="DEX 选择下拉菜单中可见 Bonk"><figcaption><p>在 DEX 选择中选「Bonk」。菜单里没有 Letsbonk 这个名称</p></figcaption></figure>

### 3. 按市值管理的常规步骤开始

核对参数后，在「运行日志」中点击「开始」，并保持当前页面打开。拉盘示例见 [Jup市值管理机器人教程](jup-volume-bot.md)，防夹刷量见 [市值防夹刷量教程](pump.fun-market-cap-anti-pinch-brush-amount.md)，砸盘与多线程见 [市值多线程快速砸盘教程](market-cap-multi-threaded-rapid-market-dumping.md)。

## 结果与注意事项

* Bonk 只是同一页「DEX 选择」里的一个选项，不是单独的 Letsbonk 产品或另一套界面。
* 每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL；另需支付网络费、Gas 优先费、交易场所费用与滑点。
* 如果代币有多个底池，请选择相应的 DEX。选错场所可能导致交易失败或产生损失。
* 运行期间必须保持当前页面打开。每一笔都是真实的链上交易。

## 常见问题

### Q: 现网还有没有叫 Letsbonk 的 DEX？

**A:** 「DEX 选择」下拉菜单里的名称是「Bonk」，没有 Letsbonk 或 LetsBonk。请按菜单标签选择。

### Q: 选了 Bonk 之后，模式和费用有变化吗？

**A:** 没有单独的一套参数。四种模式、钱包列表、运行日志和费用都与其他 DEX 选项相同，见 [Jup市值管理机器人教程](jup-volume-bot.md)。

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
