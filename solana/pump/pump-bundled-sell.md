---
description: 用多个钱包在同一区块内捆绑卖出 pump.fun 仓位。
---

# Pump一键卖出教程

**[打开工具](https://sol.gtokentool.com/zh-CN/pump/pumpSell)** <!-- tool-cta -->

「多钱包批量卖出」可以把最多约 34 个地址的卖出放进同一次捆绑执行，让出货尽量集中在一个区块内完成。页面显示服务费为每个钱包 **0.005 SOL**（会员 0.001 SOL）。关于 Jito / 贿赂小费由谁支付，表单内费用说明与页首介绍/指南不完全一致，请以你提交前页面显示为准（见下方步骤与常见问题）。

## 视频教程

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## 准备事项

1. 电脑或手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 要卖出的代币合约地址，以及持有该代币的钱包。
3. 每个参与卖出的钱包需保留少量 SOL 支付网络费；服务费按页显示从第一个钱包一次性扣除。
4. **费用（以页面当前显示为准）**：服务费每个钱包 **0.005 SOL**（会员 0.001 SOL）；贿赂小费档位默认 **0.0001** / 高速 **0.0003** / 极速 **0.0008** SOL，也可自定义。单次地址上限指南写最多 **34** 个。

## 操作步骤

### 1. 打开多钱包批量卖出页面

打开：[https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

页面标题为「多钱包批量卖出」。点击 **Connect** 连接钱包，并确认 **Solana Mainnet**。本页没有 DEX / 池类型下拉；顶栏的 PUMP / SEL 等为静态标识。

<figure><img src="../../.gitbook/assets/pump-sell-01-full.png" alt="多钱包批量卖出未连接整页"><figcaption><p>未连接时的整页：代币地址、钱包列表与加速小费；操作按钮为 Connect</p></figcaption></figure>

### 2. 输入代币地址

在「01 代币地址」中，按占位提示「请选择或输入代币地址」填写要卖出的代币。

<figure><img src="../../.gitbook/assets/pump-sell-02-token-empty.png" alt="代币地址空输入"><figcaption><p>在代币地址中选择或输入要卖出的代币</p></figcaption></figure>

### 3. 导入卖出钱包

在「02 钱包列表」中点击「导入钱包」。还可以使用「刷新钱包」「全部删除」「转账」「归集」。空状态提示：还没有导入钱包，点「导入钱包」添加。表格列包括：#、地址、SOL 余额、操作。

{% hint style="warning" %}
请只在官方页面的导入入口操作，不要把私钥发给他人或贴进聊天。导入后建议先点「刷新钱包」核对余额，再继续。
{% endhint %}

<figure><img src="../../.gitbook/assets/pump-sell-03-wallets-empty.png" alt="钱包列表空状态"><figcaption><p>钱包列表为空时，点击「导入钱包」添加；可用刷新钱包、全部删除、转账、归集</p></figcaption></figure>

### 4. 核对费用并设置贿赂小费

钱包列表内的费用说明写明：

* 服务费：每个钱包 0.005 SOL（会员 0.001 SOL），所有钱包的服务费一次性从**第一个钱包**扣。
* 贿赂小费：每提交一次只扣一次，和钱包数量无关；说明写也从**第一个钱包**扣。
* 网络费：每笔交易单独扣，谁发这笔交易就扣谁。

「03 加速小费」中选择 **默认0.0001** / **高速0.0003** / **极速0.0008**，或填写自定义小费。未连接时底部按钮为 **Connect**；连接并勾选钱包后，按页面按钮执行卖出，并在钱包中确认（本教程不提供成功结果截图）。

页首介绍与指南「费用承担方」一行还写：第一个地址付服务费，**最后一个地址付 Jito 小费**。这与表单内「贿赂小费也从第一个钱包扣」的表述不一致。请同时阅读两处说明，并以你提交前页面实际文案为准。

<figure><img src="../../.gitbook/assets/pump-sell-04-tip-fees.png" alt="费用说明与加速小费"><figcaption><p>核对服务费、贿赂小费与网络费说明，并选择加速小费档位</p></figcaption></figure>

## 结果与注意事项

* 捆绑卖出是为了让多笔卖单尽量共享同一卖前价格；仍是真实链上交易，请先小额试验。
* 请保证第一个钱包有足够 SOL 支付服务费（以及表单所写的贿赂小费，若按该说明扣费）。
* 每个钱包仍需自留网络费所需的 SOL。
* 本页无 DEX 下拉；若代币已不在 pump.fun 联合曲线，请先确认工具是否仍适用。

## 常见问题

### Q: 为什么要捆绑卖出而不是逐个卖？

**A:** 在联合曲线上，每笔卖出都会推低价格，依次卖出会越卖越差；捆绑卖出旨在让多笔卖单尽量集中执行。

### Q: 服务费和小费由谁付？

**A:** 表单费用框写：服务费与贿赂小费都从第一个钱包扣；网络费由发起该笔交易的钱包自付。页首介绍与指南另写「最后一个地址付 Jito 小费」。两边不一致时，请以提交前页面显示为准，并保证相关钱包都留有足够 SOL。

### Q: 最多支持多少个地址？

**A:** 页面指南写最多 34 个捆绑执行。

### Q: 每个钱包都需要有 SOL 吗？

**A:** 需要。每个地址要用自身余额支付网络费，即使服务费由第一个地址承担。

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
