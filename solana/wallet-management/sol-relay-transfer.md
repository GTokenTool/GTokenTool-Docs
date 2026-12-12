---
description: 通过本地生成的中转地址多次跳转发送 SOL；服务费 0.0001 SOL/中转地址。
---

# SOL中转转账教程

**[打开工具](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)** <!-- tool-cta -->

GTokenTool 的**中转转账**（平台侧栏在**批量工具**模块）通过本地生成的多个中转地址，将 SOL 从付款钱包经若干跳后送到最终接收地址。适合需要降低直接关联的转账路径。

服务费为 **0.0001 SOL / 中转地址**。另有每跳基础网络费约 **0.000005 SOL**，以及可选的 Jito 贿赂小费（默认 0.0001，也可选高速 0.0003、极速 0.0008 或自定义）。到账约等于：输入金额 − 服务费 × 中转数 − 每跳基础费 − 每跳 Jito 小费。

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），或付款私钥。
2. 最终接收地址（请反复核对；勿从不明「最近转账」记录复制）。
3. 付款钱包 SOL 充足：覆盖转账本金、服务费、网络费与 Jito 小费。
4. 网络选择 **Solana Mainnet**。演示截图可能未真正连接，实际请选主网。

## 操作步骤

### 1. 打开中转转账并选择付款来源

打开页面：[https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

付款钱包可选「钱包」或「私钥」。连接或导入后可点「刷新」。

<figure><img src="../../.gitbook/assets/07-relay-source.png" alt="付款来源"><figcaption><p>付款来源：钱包或私钥；右侧为转账路径</p></figcaption></figure>

### 2. 填写转账数量、次数与最终接收地址

* **转账数量**：例如默认 0.1 SOL。
* **最终接收钱包**：填入终点地址。
* **转账次数**：快捷 10 / 50 / 100 / 200 / 500，或自定义（即中转地址个数）。

下方会显示预估损耗 GAS、预估服务费与预估到账金额。请确保预估到账足够（过小可能导致失败）。

<figure><img src="../../.gitbook/assets/07-relay-params.png" alt="转账参数"><figcaption><p>转账数量、最终接收钱包与转账次数</p></figcaption></figure>

### 3. 设置 Jito 小费与交易回滚（可选）

贿赂小费可选默认 0.0001、高速 0.0003、极速 0.0008，或自定义。「交易回滚」默认关闭；开启后失败不收 Gas，但需支付更高 Jito 捆绑小费（页面提示实测约 0.0008 SOL 以上），一般建议不开启。

<figure><img src="../../.gitbook/assets/07-relay-tip.png" alt="高级设置"><figcaption><p>交易回滚与贿赂小费</p></figcaption></figure>

### 4. 生成中转钱包并务必保存助记词

点击「生成中转钱包」。工具在**本地**生成中转路径。

{% hint style="danger" %}
生成后请立即下载/离线保存中转钱包助记词。助记词等同私钥。未保存就继续转账，一旦中断可能导致资金滞留在中转地址且难以恢复。也可使用「已有助记词？恢复任务」在中断后继续。
{% endhint %}

<figure><img src="../../.gitbook/assets/07-relay-generate.png" alt="生成中转钱包"><figcaption><p>生成中转钱包；也可用「恢复任务」继续中断的转账</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/07-relay-transfer-restore-modal.png" alt="恢复中断任务"><figcaption><p>恢复中断的任务：粘贴 12/24 个单词</p></figcaption></figure>

### 5. 确认路径并开始转账

路径示意：起点 → N 个中转地址 → 终点。再次确认助记词已保存、接收地址无误后发起转账，并在钱包中签名。费用行：**0.0001 SOL / 地址**。

<figure><img src="../../.gitbook/assets/07-relay-path.png" alt="转账路径与费用预估"><figcaption><p>转账路径与费用预估</p></figcaption></figure>

{% hint style="info" %}
此工具在本地运行。请离线保存中转助记词；平台不会替你保管。
{% endhint %}

## 结果与注意事项

* 终点地址收到预估附近的 SOL，且可在 [Solscan](https://solscan.io) 追踪路径，即表示完成。
* 实际网络费可能略有波动。
* 丢失中转助记词且任务中断时，可能无法继续或找回滞留资金。

## 常见问题

### Q: 和普通转账有什么区别？

**A:** 普通转账直接从 A 到 B；中转转账会经过本地生成的多个中转地址再到达终点。

### Q: 要给每个中转地址预先打 SOL 吗？

**A:** 不需要。由工具按路径执行；请保证付款钱包余额覆盖全部费用与本金。

### Q: 中途失败了怎么办？

**A:** 若已保存助记词，可用「已有助记词？恢复任务」继续。未保存则风险极高。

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
