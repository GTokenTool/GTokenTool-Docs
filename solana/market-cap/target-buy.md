---
description: 把代币直接买进指定钱包地址，代币不会先落到资金钱包里。
---

# 定向买入教程

**[打开工具](https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress)** <!-- tool-cta -->

定向买入会把代币直接买进你填写的钱包地址，一行一个，代币不会先落到资金钱包里。可以用 SOL、USDC 或 USDT 支付，并自行选择交易场所。每笔买入收取 0.001 SOL 服务费，写在该笔买入交易里。列表里的地址各尝试一次后自动停止。

## 准备事项

1. 一台电脑或一部手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 要买入的代币地址，以及接收代币的钱包地址（每行一个）。
3. 一个资金钱包。本页在「资金钱包」中用「私钥」导入，没有名为「本地导入」的按钮。请不要把私钥发给任何人，也不要在聊天或截图里暴露私钥。本文不会展示已填写的私钥字段。
4. 资金钱包内准备足够的支付代币（打开页面时默认是 SOL，也可以改用 USDC 或 USDT），以及足够的 SOL，用于支付 0.001 SOL 服务费、网络费，以及收款地址还没有代币账户时创建账户所需的租金。
5. 旧地址 `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` 会重定向到现用入口。

## 操作步骤

### 1. 进入定向买入页面并确认网络

打开定向买入页面：[https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

点击右上角的 **Connect** 连接钱包，并确认网络为 **Solana Mainnet**、语言为中文。本文截图均为未连接钱包时的空状态。

<figure><img src="../../.gitbook/assets/targetbuy-enter.png" alt="定向买入页面，右上角为 Connect 和 Solana Mainnet"><figcaption><p>进入定向买入页面，连接钱包并确认网络为 Solana Mainnet</p></figcaption></figure>

### 2. 填写「买入代币」，选择支付代币和 DEX

在「01 买入代币」中，向「买入代币」字段填写代币地址，占位提示为「请输入代币地址」。

支付代币可选：SOL 原生代币（打开页面时默认）、USDC 稳定币、USDT 稳定币。

「DEX 选择」打开页面时默认是 Raydium CLMM。下拉菜单共 10 项，菜单标签依次为：Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、Pump 官网、PumpFun Swap、BoopFun、Moonit、Meteora (Believe)、Orca。页内说明里可能写成 Pump.fun、Boop.fun，步骤里以菜单标签为准。选中某个 DEX 后，「当前交易路径」会显示从支付代币到「目标代币」，并带上对应场所徽章。

页内说明写明：滑点固定为 10%（1000 bps）。本页没有可改的滑点输入框。

<figure><img src="../../.gitbook/assets/c3-targetbuy-pay-dex.png" alt="支付代币和 DEX 选择，下拉前半段"><figcaption><p>支付代币默认 SOL；DEX 选择默认 Raydium CLMM。下拉前半段包括 Raydium AMM、Raydium CPMM、Raydium CLMM、Bonk、Pump 官网</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/c3b-targetbuy-pay-dex.png" alt="DEX 选择下拉后半段"><figcaption><p>下拉后半段还包括 PumpFun Swap、BoopFun、Moonit、Meteora (Believe)、Orca</p></figcaption></figure>

### 3. 导入资金钱包

在「02 资金钱包」中，字段名是「私钥」，空状态会显示徽章「尚未导入」，输入框占位为「输入 Base58 格式的私钥」。右侧的「读取钱包」在尚未导入时不可用。导入成功后，可以查看钱包地址、SOL 余额和 TOKEN 余额。

请只在官方页面填写私钥，不要把私钥发给任何人。本文截图保持未导入状态，不会展示已填写的私钥。

全部费用由资金钱包支付：每笔买入的 0.001 SOL 服务费、网络费，以及收款地址还没有代币账户时的租金。

<figure><img src="../../.gitbook/assets/c4-targetbuy-wallet.png" alt="资金钱包：私钥、尚未导入、读取钱包"><figcaption><p>资金钱包用「私钥」导入。未导入时显示「尚未导入」，「读取钱包」不可用</p></figcaption></figure>

### 4. 填写要买入代币的钱包地址

在「03 买入参数」中，向「要买入代币的钱包地址」填写收款地址，占位提示为「每行一个钱包地址」。下方会显示「每行一个钱包地址 · 去重后的地址数量」，空状态为 0。

<figure><img src="../../.gitbook/assets/c5-targetbuy-receiver.png" alt="要买入代币的钱包地址，空状态"><figcaption><p>每行填写一个收款地址，去重后的地址数量会显示在下方</p></figcaption></figure>

### 5. 设置买入金额

默认情况下，「买入金额 · 随机」是关闭的，单一字段「买入金额」为 0.00001 SOL（固定值）。请按实际需要修改该金额，不要直接沿用页面默认值，除非你就是要买这么少。

<figure><img src="../../.gitbook/assets/c6-amount-default.png" alt="默认固定买入金额 0.00001 SOL"><figcaption><p>默认关闭「买入金额 · 随机」，「买入金额」为 0.00001 SOL</p></figcaption></figure>

如果需要随机金额，打开「买入金额 · 随机」，再填写「最小」和「最大」。页内说明写明：随机金额只抽一次，这一轮每个地址都用同一个数；想要精确数量就用固定金额。

<figure><img src="../../.gitbook/assets/c6-amount-random.png" alt="打开买入金额 · 随机后的最小和最大"><figcaption><p>打开「买入金额 · 随机」后，填写最小和最大</p></figcaption></figure>

### 6. 点击「开始」，查看执行日志

在「04 执行参数」中，空闲时按钮为「开始」，右侧显示「费用 0.001 SOL」。「执行日志」的列为 #、时间、钱包地址、HASH。空状态提示：「每次执行都会带着钱包、时间和交易哈希出现在这里。」

点击「开始」后，地址会按顺序逐个买入。走完最后一个地址后自动停止；页内说明写明中途也可以停止。某一行失败会记在日志里，然后继续下一个地址。请保持当前页面打开，直到任务结束。本文没有执行结果截图。

<figure><img src="../../.gitbook/assets/c7-targetbuy-logs.png" alt="执行参数：开始、费用 0.001 SOL、空的执行日志"><figcaption><p>点击「开始」。费用为 0.001 SOL，执行日志在空状态时显示说明文字</p></figcaption></figure>

## 结果与注意事项

* 代币会直接买进你列出的收款地址，不会先转到资金钱包再转出。
* 每笔买入收取 0.001 SOL 服务费，写在该笔买入交易里；另外还有 Solana 网络费。收款地址还没有代币账户时，创建账户的租金也由资金钱包支付。
* 滑点固定为 10%（1000 bps），本页不能改滑点。
* 请不要把资金钱包的私钥发给任何人，也不要在截图里暴露私钥。
* 任务进行期间请保持当前页面打开。每一笔都是真实的链上交易。

## 常见问题

### Q: 定向买入怎么收费？

**A:** 每笔买入收取 0.001 SOL 服务费，写在该笔买入交易里。另外还有 Solana 网络费；收款地址还没有代币账户时，创建账户的租金由资金钱包支付。

### Q: 可以用哪些代币支付？支持哪些 DEX？

**A:** 支付代币是 SOL、USDC 或 USDT，打开页面时默认是 SOL。DEX 选择的菜单标签是：Raydium AMM、Raydium CPMM、Raydium CLMM（默认）、Bonk、Pump 官网、PumpFun Swap、BoopFun、Moonit、Meteora (Believe) 和 Orca。滑点固定为 10%。

### Q: 页面上有「本地导入」按钮吗？

**A:** 没有。资金钱包区域可见的是「私钥」、徽章「尚未导入」、占位「输入 Base58 格式的私钥」，以及未导入时不可用的「读取钱包」。

### Q: 打开随机金额后，每个地址的金额都不一样吗？

**A:** 不是。区间在第一笔之前只抽一次，这一轮每个地址都用这个数。想要精确数量就用固定金额。

### Q: 其中一个地址失败了会怎样？

**A:** 这一行会在日志里标成失败，然后继续下一个地址。走完最后一个地址，或者你中途停止，整轮才结束。

### Q: 资金钱包的私钥会上传吗？

**A:** 请只在官方页面填写。不要把私钥发给任何人。本文不会展示已填写的私钥字段。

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
