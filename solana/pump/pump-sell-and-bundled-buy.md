---
description: 用一个钱包卖出，并用多个钱包在同一 Jito Bundle 中买入。
---

# Pump卖出并捆绑买入教程

**[打开工具](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)** <!-- tool-cta -->

「卖出并重新买入」用一个钱包卖出代币，并用多个其他钱包在同一 Jito Bundle 中买入；卖出与买入在同一区块完成。每个买入钱包使用自己的资金和数量。页面费用显示 **0.005 SOL**；表单费用说明写：服务费按勾选的买入钱包每个 **0.005 SOL**（会员 0.001 SOL），由**卖出钱包**一次性支付；贿赂小费每轮只收一次，也由卖出钱包支付。空表单上没有 DEX 下拉。

## 准备事项

1. 电脑或手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. 代币合约地址；一个持有该代币的卖出钱包；一个或多个有 SOL 的买入钱包。
3. 卖出钱包需留够：服务费总额、本轮贿赂小费，以及网络费。
4. **费用**：底部「费用 0.005 SOL」。表单原文：服务费按勾选的买入钱包收费，每个 0.005 SOL（会员 0.001 SOL），总额由卖出钱包一次性支付；贿赂小费每轮只收一次，由卖出钱包支付，与勾选多少个买入钱包无关；网络费每笔单独扣。指南另写：服务费 0.005 SOL × 买入地址数（VIP 0.001），由卖出钱包一次付清。贿赂小费档位 **0.0001 / 0.0003 / 0.0008** SOL。

## 操作步骤

### 1. 打开卖出并重新买入页面

打开：[https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

页面标题为「卖出并重新买入」。未连接时主操作为 **Connect**。空表单上没有 DEX 选择器。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="卖出并重新买入未连接整页"><figcaption><p>未连接整页：代币地址、卖出钱包、买入钱包与加速小费；主操作为 Connect</p></figcaption></figure>

### 2. 输入代币地址

在「01 代币地址」按「请选择或输入代币地址」填写。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="代币地址空输入"><figcaption><p>填写要卖出并重新买入的代币地址</p></figcaption></figure>

### 3. 可选：买入到指定地址

若需要，打开或填写「买入代币到指定地址（选填）」。不填则按页面默认逻辑买入到各买入钱包。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="买入到指定地址选填"><figcaption><p>可选的「买入代币到指定地址（选填）」</p></figcaption></figure>

### 4. 配置卖出钱包

在「卖出钱包设置」填写卖出钱包「私钥」，并填写「卖出数量 / TOKEN」（可用 MAX）。空状态时钱包地址与余额为空。

{% hint style="warning" %}
请只在官方页面填写私钥。卖出钱包还要支付本轮服务费与贿赂小费，请预留足够 SOL。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="卖出钱包空表"><figcaption><p>卖出钱包私钥与卖出数量；未填写时余额为空</p></figcaption></figure>

### 5. 导入买入钱包

在「02 买入钱包设置」点击「导入钱包」。还可使用「刷新钱包」「全部删除」「转账」「归集」。空状态提示：还没有导入钱包，点「导入钱包」添加。表格含勾选、地址、SOL 余额、购买数量等列。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="买入钱包空列表"><figcaption><p>买入钱包列表为空时，点击「导入钱包」添加并填写购买数量</p></figcaption></figure>

### 6. 核对费用与加速小费

表单费用说明（原文）：

* 服务费：按勾选的买入钱包收费，每个 0.005 SOL（会员 0.001 SOL），总额由卖出钱包一次性支付。
* 贿赂小费：每轮只收一次，由卖出钱包支付，与勾选多少个买入钱包无关。
* 网络费：每笔交易单独扣，谁发这笔交易就扣谁。

在「03 加速小费」选择档位或自定义。未连接时主操作为 **Connect**；底部费用 **0.005 SOL**。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="费用说明与加速小费"><figcaption><p>核对服务费、贿赂小费说明，选择加速小费；未连接时为 Connect，费用 0.005 SOL</p></figcaption></figure>

## 结果与注意事项

* 卖出与买入在同一 Jito Bundle 中提交，整包成败一致。
* 服务费按**勾选的买入钱包**计，由卖出钱包支付；请保证卖出钱包 SOL 充足。
* 空表单无 DEX 下拉。
* 本教程不展示已签名或已提交结果。

## 常见问题

### Q: 服务费按谁计、由谁付？

**A:** 按勾选的买入钱包每个 0.005 SOL（会员 0.001），由卖出钱包一次性支付；贿赂小费每轮一次，也由卖出钱包支付。指南写「0.005 SOL × 买入地址数（VIP 0.001），由卖出钱包一次付清」。

### Q: 空表单有没有 DEX 下拉？

**A:** 没有。

### Q: 「买入代币到指定地址」必填吗？

**A:** 否，标注为选填。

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
