---
description: 用多个导入钱包在同一笔 Jito Bundle 里买入 pump.fun 代币。
---

# Pump一键买入教程

**[打开工具](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)** <!-- tool-cta -->

「导入钱包批量买入」支持多个钱包经路由在同一笔 Jito Bundle 里一起买入。页面介绍写明：Pump 内盘和 PumpSwap 最多约 **10** 个钱包，Raydium 约 **15** 个；服务费 **0.005 SOL/钱包**（会员 0.001 SOL），连同 Jito 小费由**第一个导入钱包**支付；滑点固定 100%。

## 视频教程

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)），网络为 **Solana Mainnet**。
2. 要买入的代币地址，以及用于买入的导入钱包。
3. 每个钱包按页面指南预留：行内买入金额 × 1.01，再加约 0.007 SOL 的 Gas；第一个导入钱包还要覆盖服务费合计与 Jito 小费。
4. **费用（以页面当前显示为准）**：费用显示 **0.005 SOL**；贿赂小费档位默认 **0.0001** / 高速 **0.0003** / 极速 **0.0008** SOL。

## 操作步骤

### 1. 打开导入钱包批量买入页面

打开：[https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

页面标题为「导入钱包批量买入」。点击 **Connect** 连接钱包。

<figure><img src="../../.gitbook/assets/pump-buy-01-full.png" alt="导入钱包批量买入未连接整页"><figcaption><p>未连接时的整页：买入代币、钱包列表与加速小费</p></figcaption></figure>

### 2. 填写买入代币

在「01 买入代币」中，按「请选择或输入代币地址」填写或选择代币。

<figure><img src="../../.gitbook/assets/pump-buy-02-token.png" alt="买入代币空输入"><figcaption><p>选择或输入要买入的代币地址</p></figcaption></figure>

### 3. （选填）买入到指定地址

「买入代币到指定地址（选填）」的占位说明：买入的 TOKEN 到指定地址，如不填写则买入至对应账户。可使用「当前钱包」按钮（按页面提示）。

<figure><img src="../../.gitbook/assets/pump-buy-03-recv-optional.png" alt="买入到指定地址选填"><figcaption><p>可选填写接收地址；不填则买入到对应导入账户</p></figcaption></figure>

### 4. 导入钱包并填写购买数量

在「02 钱包列表」点击「导入钱包」。空状态提示：还没有导入钱包，点「导入钱包」添加。表格列包括：#、地址、SOL 余额、购买数量、操作。合计区显示地址数量、SOL 余额、买入总数量。

{% hint style="warning" %}
私钥仅在本地用于签名。请勿把私钥发给他人。导入后可用「刷新钱包」核对余额，再填写每行购买数量。
{% endhint %}

<figure><img src="../../.gitbook/assets/pump-buy-04-wallets-empty.png" alt="批量买入钱包列表空状态"><figcaption><p>导入钱包后填写各行购买数量；未导入时列表为空</p></figcaption></figure>

### 5. 设置贿赂小费并提交

在「03 加速小费」选择默认 / 高速 / 极速或自定义小费。未连接时按钮为 **Connect**；连接并核对买入总数量后，按页面按钮提交，并在钱包中确认。Bundle 未上链时，按指南不产生服务费与小费（本教程不展示成功哈希截图）。

<figure><img src="../../.gitbook/assets/pump-buy-05-tip-fee.png" alt="加速小费与费用 0.005 SOL"><figcaption><p>选择贿赂小费档位；费用显示为 0.005 SOL</p></figcaption></figure>

## 结果与注意事项

* 所有买单作为一笔 Jito Bundle 一起发出：全有或全无。
* 第一个导入钱包需覆盖服务费 × 钱包数、Jito 小费，以及填写接收地址时可能产生的代币账户租金。
* 各钱包买入金额可以不同；有空行时通常无法提交。
* 页面会自动判断代币仍在联合曲线还是已到 PumpSwap；正在迁移中的代币可能无法买入。

## 常见问题

### Q: 每个钱包需要准备多少 SOL？

**A:** 页面指南写：至少 行内金额 × 1.01 再加 0.007 SOL 的 Gas。第一个导入钱包还要支付服务费与 Jito 小费。

### Q: 所有钱包买入金额必须一样吗？

**A:** 不必。每个导入地址都有独立的购买数量字段。

### Q: 最多支持多少个钱包？

**A:** 介绍与指南写：Pump 内盘和 PumpSwap 10 个；Raydium 15 个。请以页面当前说明为准。

### Q: bundle 失败还会扣服务费和小费吗？

**A:** 按页面说明，服务费和小费都在打包交易里，bundle 没上链就不会扣；只有真正上链的交易会付各自的网络费。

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
