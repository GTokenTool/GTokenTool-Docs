---
description: 在 STON.fi 为 TON 代币添加流动性，生成 LP Token 的完整步骤。
---

# STON.fi生成流动性代币教程

**[打开工具](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

STON.fi 是 TON 上主要的 AMM 去中心化交易所之一，支持用 TON 和任意 Jetton 建池、添加和移除流动性。添加流动性后你会拿到 LP Token，代表你在池子中的份额；交易产生的手续费会体现在 LP Token 的价值里。

本教程按「连接钱包 → 选择代币 → 输入数量 → 确认」的顺序，说明在 STON.fi 添加流动性、生成 LP Token 的完整流程。

## 准备事项

1. TON 钱包：Tonkeeper（[安装教程](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）、OpenMask 或 MyTonWallet。
2. 主网 TON 用于支付 Gas，建议至少准备 5–10 TON。
3. 计划提供流动性的代币对，两边价值大致相等。
4. 确认代币合约地址和数量；建池连同 Gas 通常需要额外支出约 1.7 TON，钱包里至少 2.7 TON 才能发起交易。
5. 安全提示：从官方渠道下载钱包，先用小额测试，再操作大额资金；助记词离线保存。

## 操作步骤

### 1. 连接钱包

打开 STON.fi 的官网：[https://app.ston.fi/pools](https://app.ston.fi/pools) ，点击右上角`Connect Wallet`，连接钱包。

<figure><img src="../.gitbook/assets/1 (37).png" alt=""><figcaption></figcaption></figure>

弹出一列钱包让你选择，选择这个Tonkeeper钱包，然后会弹出钱包插件，点击连接钱包。

<figure><img src="../.gitbook/assets/2 (32).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (28).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. 生成流动性

点击页面的`Add liquidity`，并选择你要加池的代币。

<figure><img src="../.gitbook/assets/5 (22).png" alt=""><figcaption></figcaption></figure>

输入代币合约地址，并且确定要添加的代币数量。

<figure><img src="../.gitbook/assets/6 (21).png" alt=""><figcaption></figcaption></figure>

### 3. 确认交易

确认无误后，点击`Confirm`，会弹出钱包，在钱包里确认即可。

## 结果与注意事项

* 钱包确认后，池子页面能看到对应的 LP Token，即表示流动性添加成功。
* 建池连同 Gas 通常需要额外支出约 1.7 TON；钱包里至少 2.7 TON 才能发起交易。
* LP Token 的价值会随池中资产比例变化，这是 AMM 池的正常现象，包含无常损失因素；手续费收益体现在 LP Token 的价值增长里，STON.fi 不单独显示。
* 如果你不想单独到 STON.fi 操作，GTokenTool TON 站也提供流动性工具，平台服务费 2 TON/次，链上 Gas 另付：[创建流动性](https://ton.gtokentool.com/fluidity/create) · [添加流动性](https://ton.gtokentool.com/fluidity/add) · [移除流动性](https://ton.gtokentool.com/fluidity/remove) · [销毁流动性](https://ton.gtokentool.com/fluidity/burn)

## 常见问题

### Q: STON 上面没有代币头像怎么办？

**A:** 需要在 STON 完成申请，且池子内有超过 1 万 U 的流动性，才能进入 STON 的默认列表并获得头像。申请链接：[https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### Q: 创建流动性的时候提示余额不够？

**A:** 在 STON 创建池子，连同 Gas，需要额外支出约 1.7 个 TON，钱包里至少 2.7 TON 才能发起交易。

### Q: 在 STON 上面交易需要支付费用吗？

**A:** 每笔交易需要支出 0.3% 的费用，其中 0.2% 用于增加资金池规模、支付给流动性提供者，0.1% 支付给 STON.fi 协议。

### Q: 为什么我的 LP Token 价值在变化？

**A:** 这是 AMM 池的正常现象，价值随池中资产比例变化而变化，包含无常损失因素。

### Q: 添加流动性后为什么看不到收益？

**A:** 收益通过 LP Token 本身价值增长体现，STON.fi 不单独显示手续费收益。

### Q: 最小流动性添加量是多少？

**A:** 理论上无最低限制，但 Gas 费占比过高时不经济，建议至少价值 10 TON 以上。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
