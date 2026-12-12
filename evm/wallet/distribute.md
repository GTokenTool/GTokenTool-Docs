---
description: 通过多个中转钱包分批、随机间隔发放启动资金，切断直接转账关联。
---

# 隐匿转账

**[打开工具](https://www.gtokentool.com/wallet/distribute?chainId=56)** <!-- tool-cta -->

隐匿转账从一个有钱的地址给一批新钱包发启动资金，但不是让同一个地址直接转给每个钱包：钱会经过若干中转地址，金额和时间间隔随机化，每个地址一笔独立交易，降低“一笔转账就归堆”的直观关联。

三步走：生成中转钱包 → 打钱 → 看进度。

## 准备事项

1. 一个 EVM 钱包工具页面：[https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56)。
2. 出钱钱包的私钥，钱包里准备足够的 BNB 付转出金额、服务费和每一跳 Gas。
3. 要接收启动资金的地址。
4. 中转数量：一般 1–5 个；金额大、想更稳可以多填，但每多一个中转就多一次 Gas 和等待。

## 操作步骤

### 1. 生成中转钱包

在 STEP 01 里填写中转数量，点「生成 1 个中转」或按数量生成。中转钱包在本地生成，不用另外准备。

<figure><img src="../../.gitbook/assets/wallet-distribute-step1.png" alt=""><figcaption><p>STEP 01：填写中转数量并生成中转钱包</p></figcaption></figure>

生成后页面会显示助记词。确认已经离线保存，勾选「助记词我已经存好了」，再点下一步。

<figure><img src="../../.gitbook/assets/wallet-distribute-generated.png" alt=""><figcaption><p>中转钱包生成后保存助记词</p></figcaption></figure>

### 2. 打钱

进入 STEP 02，填写：

* **出钱钱包私钥**：当前持有这笔钱的地址。
* **转出金额**：从这个钱包转出多少；点「全部转出」会清空该钱包。
* **到账地址**：最后接收资金的钱包或交易所存款地址。

页面会显示中转 Gas、服务费、出钱钱包 Gas 和预计到账。

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>STEP 02：填写出钱钱包、金额和到账地址</p></figcaption></figure>

### 3. 看进度

点「开始打钱」，按页面提示逐笔确认。进入 STEP 03 可以查看每一跳的进度和交易状态。

## 结果与注意事项

* 每增加一个中转地址收 0.0001 BNB，每一跳的 Gas 另算；换到其它链收 0.0001 个主币。
* 中转越多越难被串起来，但越慢、越贵；一般 1–5 个够用。
* 它只能降低“直接转账”的关联，链上不存在绝对匿名；时间和金额习惯仍可能被分析。
* 中转助记词必须离线保存；丢失后中断可能无法继续，资金可能滞留在中转地址。

## 常见问题

### Q: 能保证完全无法追踪吗？

**A:** 不能。它降低的是最直观的直接转账关联，链上分析仍可能用其它特征做聚类。

### Q: 中转地址要几层？

**A:** 默认一层就够：资金先进中转，再由中转分散发出。层数越多越慢、越贵。

### Q: 收费怎么算？

**A:** 每增加一个中转地址 0.0001 BNB，每一跳 Gas 另算；其它链按 0.0001 主币。

### Q: 助记词丢了怎么办？

**A:** 中断后可能无法继续，资金可能滞留在中转地址。生成后立刻离线保存，别只留在浏览器里。

## 连接 GTokenTool

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/GTokenTool/GTokenTool-Docs)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
