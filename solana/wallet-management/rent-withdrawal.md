---
description: 关闭当前钱包的代币账户以回收租金；服务费为回收金额的 5%。
---

# Solana租金回收教程

**[打开工具](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)** <!-- tool-cta -->

在 Solana 上，每个代币账户会锁定约 **0.00204 SOL** 租金。GTokenTool 的**租金回收**工具可扫描并关闭空置或不再需要的代币账户，把租金退回钱包。支持 Token-2022。页面提供「当前钱包」与「批量导入钱包」两种模式；批量用法见[批量租金回收教程](rent-bulk-withdrawal.md)。

服务费为回收金额的 **5%**（约每账户 **0.0001 SOL**）。钱包余额需大于 **0.001 SOL** 才能回收（用于支付网络费）。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 曾接收过代币、存在空置或可关闭账户的钱包。
3. 钱包留有至少约 **0.001 SOL** 支付网络费。
4. 网络选择 **Solana Mainnet**。演示截图可能显示「Connect」而未真正连接，实际请连接并选主网。

## 操作步骤

### 1. 打开租金回收并连接钱包

打开页面：[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

选择 **Solana Mainnet**，点击「Connect」。默认在「当前钱包」页签。

<figure><img src="../../.gitbook/assets/04-rent-top.png" alt="租金回收当前钱包"><figcaption><p>关闭账户-回收 Solana（当前钱包）</p></figcaption></figure>

### 2. 阅读安全须知并筛选账户

务必先打开「安全须知，请先看一遍」：

1. 回收空账户一般无影响，可放心领取对应租金。
2. **非空账户**回收会先燃烧 Token 或 NFT 再关闭，请确认已无价值。
3. 回收金额来自关闭账户本身，与账户内代币数量无关（持有 1 个或 10 万个，租金相同）。
4. 预估金额可能与实际略有差异，以成交为准。

<figure><img src="../../.gitbook/assets/04-rent-recovery-safety-notice.png" alt="安全须知"><figcaption><p>安全须知弹层</p></figcaption></figure>

可用筛选「全部 / 空置账号」，再「全选」或逐项勾选。可打开「回收空账户」以同时关闭空置账户。

### 3. 确认并签名回收

核对「预计回收」与待关闭账户数后，按页面按钮发起回收，并在钱包中确认。费用行会提示本笔服务费为 5%。

<figure><img src="../../.gitbook/assets/04-rent-list.png" alt="代币列表与回收空账户"><figcaption><p>代币列表与「回收空账户」开关</p></figcaption></figure>

{% hint style="danger" %}
非空账户一旦燃烧不可撤销。请再次确认列表中没有仍有价值的代币或 NFT。
{% endhint %}

### 4. 需要批量多个私钥时

切换到「批量导入钱包」页签（URL 会变为 `rentRecovery?mode=batch`），流程见批量教程。也可从[批量入口](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)进入（会跳转到同一页面的批量模式）。

<figure><img src="../../.gitbook/assets/04-rent-recovery-batch-mode.png" alt="批量导入钱包页签"><figcaption><p>同一页面的「批量导入钱包」模式</p></figcaption></figure>

## 结果与注意事项

* 页面提示回收成功，且钱包 SOL 增加，可在 [Solscan](https://solscan.io) 核对交易。
* 每个关闭账户约返还 **0.00204 SOL**，其中约 5% 为服务费。
* USDC 等规则以批量模式页面提示为准；当前钱包模式请以列表可选账户为准。

## 常见问题

### Q: Solana 账户租金是什么？

**A:** 每个代币账户需锁定一定 SOL 才能存续；关闭账户后，该租金可退回。

### Q: 空账户和非空账户有什么区别？

**A:** 空账户余额为 0，关闭即可取回租金。非空账户会先销毁余额再关闭，过程不可逆。

### Q: 为什么提示余额不足？

**A:** 钱包需大于约 0.001 SOL 以支付网络费。可先转入少量 SOL 再试。

## 连接 GTokenTool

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
