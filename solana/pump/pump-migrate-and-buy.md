---
description: 在 pump.fun 联合曲线上先买入，再迁移到 PumpSwap，并在同一 Jito Bundle 中从新池继续买入。
---

# Pump迁移并买入教程

**[打开工具](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)** <!-- tool-cta -->

「Pump 迁移并买入」在已完成的 pump.fun 联合曲线上先买入，再触发迁移到 PumpSwap，并在同一个 Jito Bundle 中从新池继续买入。内盘与外盘是两套钱包表。黄色提示写明地址上限与付费方。未连接时主操作为 **Connect**，不会出现「模拟交易结果」「捆绑买入」按钮（这些文案出现在黄条与指南里）。页面底部费用 **0.005 SOL**（单价）；指南写服务费按全部钱包数计，由第一个外盘钱包一次付清。空表单没有 DEX / PumpFun 选择器。

## 准备事项

1. 电脑或手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. 已在联合曲线上、准备迁移的代币合约地址。
3. 内盘与外盘买入钱包，以及各自买入金额；第一个外盘钱包需能支付 Jito 小费与服务费，并签名发起迁移。
4. **费用与上限**：
   * 黄条原文：内盘最多 **12** 个钱包；外盘上限随内盘数量递减（内盘 1–4 / 5–8 / 9–12 个时分别为 **6 / 4 / 2** 个）。Jito 小费与 **0.005 SOL / 钱包** 的服务费都由**第一个外盘钱包**支付；每个钱包仍需自备买入金额与网络费。
   * 指南原文：服务费 **0.005 SOL × 全部钱包数（内盘 + 外盘，VIP 0.001）**，由第一个外盘钱包在迁移交易里一次付清；页面底部 Fee 显示的是单价。
   * 贿赂小费档位 **0.0001 / 0.0003 / 0.0008** SOL。

## 操作步骤

### 1. 打开 Pump 迁移并买入页面

打开：[https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

页面标题为「Pump 迁移并买入」。未连接时可见 **Connect**。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="迁移并买入未连接整页"><figcaption><p>未连接整页：买入代币、内盘/外盘钱包、加速小费与黄条说明；主操作为 Connect</p></figcaption></figure>

### 2. 输入买入代币

在「01 买入代币」填写代币地址。本页空表单没有 DEX / PumpFun 选择器（工具面向 Pump）。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="买入代币空输入"><figcaption><p>填写要迁移并买入的代币；无 DEX 下拉</p></figcaption></figure>

### 3. 配置内盘买入钱包

在「02 内盘买入钱包设置」点击「导入钱包」，填写购买数量。空状态：还没有导入钱包，点「导入钱包」添加。还可使用刷新、全部删除、转账、归集。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="内盘买入钱包空表"><figcaption><p>内盘钱包列表为空时，导入钱包并填写购买数量；上限见黄条</p></figcaption></figure>

### 4. 配置外盘买入钱包

在「03 外盘买入钱包设置」同样导入钱包并填写购买数量。第一个外盘钱包将支付服务费与 Jito 小费，并签名发起迁移。

{% hint style="warning" %}
请保证第一个外盘钱包 SOL 充足。私钥只在官方页面导入，不要发给他人。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="外盘买入钱包空表"><figcaption><p>外盘钱包列表；第一个外盘钱包承担服务费、小费并发起迁移</p></figcaption></figure>

### 5. 阅读黄条、设置小费

在「04 加速小费」选择档位。请完整阅读黄色说明（原文要点）：内盘买入、迁移与外盘买入签进同一个 Jito Bundle，按此顺序执行，整包要么一起上链，要么一起失败；内盘最多 12；外盘 6/4/2 视内盘数量；Jito 小费与 0.005 SOL/钱包服务费由第一个外盘钱包支付；「模拟交易结果」只做整包模拟，不广播交易。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="加速小费与黄色说明"><figcaption><p>贿赂小费档位与黄色地址上限、付费方说明</p></figcaption></figure>

### 6. 连接后再模拟与捆绑买入

未连接时，表单主操作是未点击的 **Connect**，不会显示「模拟交易结果」或「捆绑买入」。指南「怎么做」写：先点「模拟交易结果」在 mainnet 整包模拟（不广播），确认无误后再点「捆绑买入」。连接钱包后，请按屏幕上实际出现的按钮操作，并在钱包中确认。底部费用显示 **0.005 SOL**（单价）。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="未连接时的 Connect 与费用"><figcaption><p>未连接时仅见 Connect 与费用 0.005 SOL；模拟/捆绑买入按钮需连接后按页面显示操作</p></figcaption></figure>

## 结果与注意事项

* 内盘买入 → 迁移 → 外盘买入在同一 Bundle，全成或全败。
* 地址上限与付费方以黄条为准；底部 Fee 是单价，总额按指南公式估算。
* 未连接时不会出现「模拟交易结果」「捆绑买入」按钮。
* 本教程不展示已签名或已提交结果。

## 常见问题

### Q: 内盘、外盘最多多少个钱包？

**A:** 黄条：内盘最多 12；外盘在内盘 1–4 / 5–8 / 9–12 时分别为 6 / 4 / 2。

### Q: 服务费谁付、怎么算？

**A:** 黄条：Jito 小费与 0.005 SOL/钱包服务费由第一个外盘钱包支付。指南：0.005 SOL × 全部钱包数（内盘+外盘，VIP 0.001），在迁移交易里一次付清；底部 Fee 为单价。

### Q: 为什么看不到「模拟交易结果」？

**A:** 未连接钱包时表单只显示 Connect。模拟与捆绑买入文案在黄条/指南中；连接后按页面实际按钮操作。

### Q: 有没有 DEX 选择？

**A:** 空表单没有 DEX / PumpFun 选择器。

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
