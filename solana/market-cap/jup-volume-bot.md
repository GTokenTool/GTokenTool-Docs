---
description: 在市值管理页面选择代币对和 DEX，导入钱包后按拉盘、砸盘、刷交易量或防夹刷量执行批量交易。
icon: robot
---

# Jup市值管理机器人教程

市值管理可以预设并自动执行交易指令，在所选 DEX 上批量下单。Jup 入口、Raydium 入口，以及文档里的防夹刷量、多线程砸盘、Bonk（Letsbonk）教程，指的都是同一个「市值管理」页面，只是默认 DEX 或讲解的模式不同。

本篇从 Jup 入口讲起，打开后默认 DEX 为 PumpFun AMM，并以「拉盘」作为完整示例。防夹刷量、砸盘与多线程、Bonk 选项、Raydium 入口的说明见文末链接。

## 视频演示

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## 准备事项

1. 一台电脑或一部手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 目标代币地址。基础代币（价值币）打开页面时默认是 SOL。
3. 要执行交易的钱包。在「钱包列表」中点击「导入钱包」添加。请不要把私钥发给任何人，也不要在聊天或截图里暴露私钥。
4. 导入的钱包需要自备 SOL，用于支付平台服务费、网络费和 Gas 优先费；买入时还要有足够的基础代币。
5. 费用：市值管理每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL；每笔交易仍需支付 Solana 网络费、Gas 优先费、交易场所费用与滑点。连接钱包用于校验会员身份和展示余额，真正的交易由导入的钱包签名。
6. 运行期间必须保持当前页面打开。关掉标签页后，不会有服务器继续下单。

## 操作步骤

### 1. 进入市值管理页面并确认网络

打开市值管理页面：[https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

左侧导航为「市值」，右侧栏为「本模块 · 市值管理」。页面标题是「市值管理」，默认 DEX 为 PumpFun AMM。旧地址 `https://sol.gtokentool.com/zh-CN/market/marketManagement` 会重定向到本页。

点击右上角的 **Connect** 连接钱包，并确认网络为 **Solana Mainnet**、语言为中文。本文截图均为未连接钱包时的空状态。

页面上方有「市值管理」「运行历史」两个标签，以及「全屏」。其下是「数据报表」（标注「当前数据每 40 秒自动刷新」）和「校验余额」。

<figure><img src="../../.gitbook/assets/jup-enter.png" alt="市值管理页面，左侧为市值，默认 DEX 为 PumpFun AMM"><figcaption><p>从 Jup 入口进入市值管理，连接钱包并确认网络为 Solana Mainnet</p></figcaption></figure>

### 2. 选择代币对和 DEX

在「代币对」（01）中，点击「选择目标代币」填写目标代币。「基础代币（价值币）」默认是 SOL（截图中地址显示为 So11...1112）。点击后会出现「选择基础代币」窗口，列表为：SOL / Wrapped SOL、USDC / USD Coin、USDT / USDT、USD1 / USD1、ANTFUN / ANTFUN。

<figure><img src="../../.gitbook/assets/d2-jup-token.png" alt="代币对：选择目标代币，基础代币为 SOL，DEX 为 PumpFun AMM"><figcaption><p>选择目标代币和基础代币。Jup 入口默认 DEX 为 PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d3-jup-base.png" alt="选择基础代币窗口"><figcaption><p>选择基础代币：SOL、USDC、USDT、USD1、ANTFUN</p></figcaption></figure>

「DEX 选择」在 Jup 入口默认是 PumpFun AMM。下拉菜单共 11 项，菜单标签依次为：Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、PUMP、PumpFun AMM、BoopFun、Moonit、Meteora、Orca、Believe。菜单里没有 Letsbonk 或 LetsBonk 这个名称，也没有名为 Raydium Auto、RaydiumV2、RaydiumV3 的选项，页面上也没有单独的「池子类型」控件。

页内说明提到，Raydium Auto 会在 AMM v4 / CPMM / CLMM 中自动选池；这是说明里的说法，下拉菜单里并没有「Raydium Auto」这一项。常见问题中写明：一次跑多个代币时，这些代币必须使用同一种池子类型。

代币对下方有「使用必看」提示：买入滑点不宜设置过高，买入时不宜过快，否则有被夹子机器人攻击的风险；如果有多个底池，请选择相应的 DEX。因设置或选池不当造成的经济损失，平台概不负责。请以页面提示为准。

<figure><img src="../../.gitbook/assets/d9-jup-dex.png" alt="DEX 选择下拉前半段"><figcaption><p>DEX 选择前半段：Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、PUMP、PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d9b-jup-dex.png" alt="DEX 选择下拉后半段"><figcaption><p>DEX 选择后半段：PumpFun AMM、BoopFun、Moonit、Meteora、Orca、Believe</p></figcaption></figure>

### 3. 导入钱包

在「钱包列表」（06）中，按钮为「导入钱包」「刷新钱包」「全部删除」「全部卖出」，以及「转账」「归集」。表格列为：#、地址、SOL 余额、操作、买入、卖出。空状态提示：还没有导入钱包，点「导入钱包」添加。底部显示已导入钱包和已勾选钱包数量。

「全部卖出」用于把所选钱包内的目标代币卖出。本文只说明按钮用途，没有执行「全部卖出」。建议每次使用前点击「刷新钱包」，查看最新余额。请不要在教程或聊天中粘贴私钥。

<figure><img src="../../.gitbook/assets/d4-jup-wallets.png" alt="钱包列表空状态"><figcaption><p>点击「导入钱包」添加。未导入时列表为空</p></figcaption></figure>

### 4. 先看四种模式，再以「拉盘」为例设置参数

「模式」（02）有四个选项：拉盘、砸盘、刷交易量、防夹刷量。Raydium 入口也是这四个模式。

* **拉盘：** 默认金额为「固定」0.01 SOL，也可以选「全部」「随机」「随机百分比」。执行间隔（秒）默认 0 到 1，滑点 (%) 默认 10，GAS 默认选中「默认」且数值为 500000（不是「快速」）。高级设置默认关闭：多线程、多币同刷、最高买入限额、刷单轮数、即买即卖。没有「目标价格」字段。
* **砸盘：** 默认金额为「固定」1000（截图中没有 SOL 后缀）。执行间隔、滑点和 GAS 与拉盘相同。高级设置默认关闭：多线程、多币同刷、刷单轮数。详细步骤见 [市值多线程快速砸盘教程](market-cap-multi-threaded-rapid-market-dumping.md)。
* **刷交易量：** 买入概率 (%) 默认 50，卖出概率 (%) 默认 50，买入金额（SOL）默认 0.01 到 0.02，卖出金额百分比 (%) 默认 40 到 60，卖出代币最小阈值（）默认 1。执行参数同上。高级设置默认关闭：多线程、多币同刷、刷单轮数。
* **防夹刷量：** 金额选项与拉盘相同，默认也是「固定」0.01 SOL。高级设置默认关闭：多线程、多币同刷、代币作为手续费、闪电贷、刷单轮数。详见 [Jup市值防夹刷量教程](pump.fun-market-cap-anti-pinch-brush-amount.md)。

高级设置的说明是：「可选功能都收在这里，默认折叠；不需要就别动它。」

本篇以「拉盘」为例：确认模式为「拉盘」，核对金额、执行间隔、滑点和 GAS 后，再按需要打开高级设置。

<figure><img src="../../.gitbook/assets/d5-jup-pump.png" alt="拉盘模式的默认金额、执行参数和高级设置"><figcaption><p>以「拉盘」为例：默认固定 0.01 SOL，执行间隔 0 到 1 秒，滑点 10%，GAS 默认 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d6-jup-dump.png" alt="砸盘模式默认参数"><figcaption><p>砸盘模式一览。完整步骤见市值多线程快速砸盘教程</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d7-jup-volume.png" alt="刷交易量模式默认参数"><figcaption><p>刷交易量模式一览：买入和卖出概率、买入金额区间、卖出金额百分比</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/d8-jup-anti.png" alt="防夹刷量模式默认参数"><figcaption><p>防夹刷量模式一览。完整步骤见 Jup 市值防夹刷量教程</p></figcaption></figure>

### 5. 点击「开始」，查看运行日志

在「运行日志」（07）中，按钮为「开始」和「停止」。未选择代币时，「当前价格」可能显示为 $ NaN。还可以使用「清空日志」和「查流动性池」（本文只说明按钮名称，没有点击「查流动性池」）。右侧显示「费用: 0.001 SOL」。

点击「开始」后请保持当前页面打开，需要结束时点击「停止」。运行结果会出现在日志里。本文没有执行结果截图。

<figure><img src="../../.gitbook/assets/d10-jup-logs.png" alt="运行日志：开始、停止、费用 0.001 SOL"><figcaption><p>点击「开始」。费用为 0.001 SOL。未选择代币时，当前价格可能显示为 $ NaN</p></figcaption></figure>

## 结果与注意事项

* Jup 入口、Raydium 入口以及防夹刷量、砸盘、Bonk 相关教程，用的是同一个「市值管理」页面。
* 每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL；另需支付网络费、Gas 优先费、交易场所费用与滑点。
* 买入滑点不要设得过高，买入也不要过快，否则有被夹子机器人攻击的风险。如果代币有多个底池，请选择对应的 DEX。
* 运行期间必须保持当前页面打开。关掉标签页后，不会有服务器继续下单。
* 每一笔都是从你导入的钱包发出的真实链上交易，会留下公开记录。
* 当前页面表单和帮助中没有 Token2022、Ultra、GMGN、RPC 或智能滑点相关文案，本文不再沿用旧教程里的这些说法。

## 常见问题

### Q: 必须连接钱包吗？只导入私钥可以吗？

**A:** 连接钱包用于校验会员身份和展示余额；真正的交易由导入的钱包签名。导入的钱包仍需自备 SOL 支付网络费与优先费，买入时还要有基础代币。请不要把私钥发给任何人。

### Q: 跑一轮大概花多少钱？

**A:** 市值管理每笔钱包交易收取 0.001 SOL 平台服务费，会员价为 0.0001 SOL，另加网络费、优先费、场所费用与滑点。请以页面「费用: 0.001 SOL」和页内「成本与提交」说明为准。

### Q: 下拉菜单里为什么没有 Raydium Auto？

**A:** 页内说明提到 Raydium Auto 会在 AMM v4 / CPMM / CLMM 中自动选池，但「DEX 选择」下拉菜单里没有「Raydium Auto」这一项。请按菜单标签选择，例如 Raydium AMM、Raydium CPMM 或 Raydium CLMM。

### Q: 刷新或关闭页面会怎样？

**A:** 循环运行在当前页面里。离开页面就会停止。参数与运行历史可以留在本地，但关掉标签页后不会有服务器继续下单。整段任务期间请保持标签页打开。

### Q: 这些交易会公开上链吗？

**A:** 会。每一笔都是真实的链上交换，会产生真实费用并留下公开记录。

### Q: 防夹刷量、砸盘、Bonk 和 Raydium 入口怎么用？

**A:** 它们都在同一个「市值管理」页面上。见 [Jup市值防夹刷量教程](pump.fun-market-cap-anti-pinch-brush-amount.md)、[市值多线程快速砸盘教程](market-cap-multi-threaded-rapid-market-dumping.md)、[Letsbonk代币使用Jup市值教程](jup-market-cap-management-robot-letsbonk.md)、[Raydium市值管理机器人教程](raydium-volume-bot.md)。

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
