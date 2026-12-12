---
description: Solana 批量转账：一次签名向多个地址发送 SOL 或 SPL 代币。
---

# Solana批量转账教程

**[打开工具](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)** <!-- tool-cta -->

GTokenTool 的批量转账工具用于从**一个钱包**向多个地址发送 SOL 或 SPL 代币：填写代币、粘贴或上传收款地址与数量，确认后按批签名发送。适合空投、奖励分发和多地址调配。

平台服务费为 **0.004 SOL / 笔**。SOL 每笔最多 **19** 个地址，SPL 代币每笔最多 **8** 个地址；地址较多时会拆成多笔交易，需多次签名。

## 视频教程

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 要转出的 SOL 或 SPL 代币，以及收款地址列表。
3. 钱包里留够 SOL：除服务费外，还需覆盖网络费；若收款地址是新地址，转 SOL 时还会占用约 **0.001 SOL** 的账户租金。
4. 网络选择 **Mainnet（Main）**。演示截图可能显示「Connect」而未真正连接，实际操作请连接钱包并选主网。

## 操作步骤

### 1. 打开批量转账并连接钱包

打开页面：[https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

右上角选择 **Solana Mainnet**，点击「Connect」连接钱包。连接成功后可在确认区看到余额等信息。

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="批量转账表单"><figcaption><p>批量转账表单（转账资产 / 收款地址 / 确认）</p></figcaption></figure>

### 2. 选择要转出的资产

在「转账资产」中填写代币 Mint 地址；**留空则批量转 SOL**。填写后可看到对应余额。支持 SPL Token-2022 手续费类代币。

页面会提示：新地址首次收到 SOL 需约 **0.001 SOL** 租金；向新地址转 SOL 时建议金额大于 **0.002 SOL**，以免余额过低不便后续使用。

### 3. 填写收款地址与数量

在「收款地址」编辑区按行填写，格式为：

```
地址,数量
```

也可只填地址，再点「自动填写数量」统一补金额。支持：

* **上传文件**：导入地址或「地址,数量」列表
* **清空**：清空当前编辑区
* **+ 随机地址**：生成示例用随机地址（正式转账请换成真实收款地址）

系统会去重并显示去重后的地址数量。右侧「确认」区会汇总所需总量、余额与地址数。

### 4. 自动填写数量（可选）

点击「自动填写数量」，可选择：

* **统一金额**：所有地址使用同一数量
* **按范围随机**：在最小 / 最大之间为每个地址随机填数量

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="自动填写统一金额"><figcaption><p>自动填写金额：统一金额</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="自动填写按范围随机"><figcaption><p>自动填写金额：按范围随机</p></figcaption></figure>

### 5. 核对并发送交易

确认右侧汇总无误后，点击「Connect」旁的发送按钮（已连接时为发送交易）。钱包会弹出确认；按批签名即可。

* SOL：每笔最多 19 个地址
* SPL：每笔最多 8 个地址

地址超过单笔上限时，需分多笔签名。全部完成后，页面会提示转账结果。

{% hint style="info" %}
私钥与签名均在前端完成，平台不会存储你的私钥。若仍不放心，可用金额较小的新钱包操作。
{% endhint %}

## 结果与注意事项

* 页面提示成功，且可在 [Solscan](https://solscan.io) 用交易哈希或收款地址核对，即表示该批已上链。
* 费用与限额以页面底部提示为准（当前为 0.004 SOL / 笔；SOL 19 地址、SPL 8 地址）。
* 新收款地址收 SOL 会占用租金；金额过小可能导致该地址几乎无法再发起交易。

## 常见问题

### Q: 每个地址可以转不同数量吗？

**A:** 可以。按 `地址,数量` 逐行填写，或用「按范围随机」自动填充不同数量。

### Q: 如何导入收款地址？

**A:** 可手动粘贴，也可点「上传文件」导入。支持纯地址列表，或「地址,数量」格式。

### Q: 地址和余额都对，为什么失败？

**A:** 多为节点或网络抖动。可换节点、刷新后重试；并确认 SOL 余额够付服务费与网络费。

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
