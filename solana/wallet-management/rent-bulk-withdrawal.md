---
description: 在租金回收页的「批量导入钱包」模式中，批量关闭账户并取回租金；服务费 5%。
---

# Solana批量租金回收教程

**[打开工具](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)** <!-- tool-cta -->

批量租金回收与「当前钱包」租金回收是**同一工具**的不同页签。打开批量入口会跳转到：

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

（`/walletManagement/batchRentRecovery` 也会重定向到上述地址。）

在此模式可导入多个钱包私钥，一次扫描并关闭闲置账户。服务费仍为回收金额的 **5%**。页面提示：每个地址需约 **0.00001 GAS**，余额大于 **0.001 SOL** 才能回收；**推荐使用代付钱包**，由代付钱包支付 GAS。**USDC 不会被回收。**

## 视频教程

{% embed url="https://youtu.be/gRyFP1W362k" %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），用于连接与（可选）代付 Gas。
2. 待回收钱包的私钥列表（每行一个），或可上传的文件。
3. 代付钱包或各待回收钱包留有足够 SOL（推荐代付）。
4. 网络选择 **Solana Mainnet**。演示截图可能未真正连接，实际请选主网。

## 操作步骤

### 1. 打开批量模式

打开：[https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

确认已落在「批量导入钱包」页签，标题仍为「关闭账户-回收 Solana」，副文案为批量关闭闲置账户、取回租金。

<figure><img src="../../.gitbook/assets/05-bulk-top.png" alt="批量租金回收表单"><figcaption><p>批量导入钱包：服务费、导入钱包与关闭所有账户</p></figcaption></figure>

也可从[租金回收](rent-withdrawal.md)页切换页签进入。

### 2. 导入钱包

点击「导入钱包」，选择「本地钱包助手」或「手动导入钱包」。手动导入时按行粘贴私钥或上传文件，系统去重；可勾选「同时保存到本地钱包助手」。

<figure><img src="../../.gitbook/assets/05-batch-rent-recovery-import-modal.png" alt="批量导入弹窗"><figcaption><p>导入钱包弹窗（每行一个私钥）</p></figcaption></figure>

{% hint style="warning" %}
私钥仅在本地签名。使用涉及私钥的功能后，建议及时更换钱包；切勿因嫌麻烦忽视安全。
{% endhint %}

导入后可查看：钱包地址、所有账户、空账户、可领取 SOL、状态、余额等。可点「刷新钱包」重新扫描。

### 3. 选择关闭范围

默认处理空账户。打开「关闭所有账户」后，会关闭扫到的全部账户——**非空账户会先销毁里面的代币**，而不只是空置账户。请确认无价值后再开启。

### 4. 代付 Gas 与接收地址（推荐）

开启「代付Gas（推荐）」，用余额充足的钱包支付各地址所需 GAS。

「接收地址」可将回收的 SOL 打到指定地址；不填则回到对应账户。也可选「当前钱包」。

### 5. 确认回收

核对汇总（全部账户数量、可领取 SOL、选中数量等）后点击「回收」，并完成签名。完成后点「刷新钱包」核对状态。

<figure><img src="../../.gitbook/assets/05-bulk-list.png" alt="批量钱包列表"><figcaption><p>钱包列表：地址、账户数、可领取 SOL 与状态</p></figcaption></figure>

{% hint style="danger" %}
1. 关闭非空账户会销毁代币/NFT，不可撤销。
2. 回收金额与账户内代币数量无关，只与关闭账户退回的租金有关。
3. 预估与实际可能略有差异。
4. 每个地址约需 0.00001 GAS，余额需大于 0.001 SOL；推荐代付。
5. USDC 不会被回收。
{% endhint %}

## 结果与注意事项

* 状态更新且 SOL 到账（原地址或指定接收地址），可在 [Solscan](https://solscan.io) 核对。
* 服务费 5%；具体以页面「费用」行为准。
* 与「当前钱包」模式共用同一套关闭账户逻辑，只是支持多私钥批量。

## 常见问题

### Q: 可以把租金统一收到一个地址吗？

**A:** 可以。填写「接收地址」即可；不填则回到各对应账户。

### Q: 导入钱包没 SOL 还能回收吗？

**A:** 可以，若开启代付 Gas，并由代付钱包支付网络费。请保证代付钱包余额充足。

### Q: 和「当前钱包」租金回收有什么区别？

**A:** 同一页面的两个页签。当前钱包处理已连接钱包；批量模式可导入多个私钥一次处理。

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
